# Cyberpunk 2077's navmesh format (patch 2.5)

Findings from inspecting `navigation_3_-28_1_3.streamingsector` in WolvenKit 9.1.0,
checked against WolvenKit's own reader (`WolvenKit.RED4/Archive/IO/TilesReader.cs`,
`Archive/Buffer/TilesStruct.cs`).

**Summary: each navmesh tile is a Recast/Detour `dtMeshTile` blob**, built with
triangles only (`DT_VERTS_PER_POLYGON = 3`) and 64-bit poly refs. The only
difference from stock Detour found so far is the off-mesh connection record (40
bytes instead of 36).

## How the pieces fit

```
navigation_<x>_<y>_<z>_<lvl>.streamingsector       (sector, streamed with the world)
  nodes[] worldNavigationNode
    navigationTileResource -> base\worlds\03_night_city\sectors\_generated\navigation\resources\navigation_<x>_<y>_<n>.navmesh

<name>.navmesh  (worldNavigationTileResource)
  agentSize          Human (one resource per agent size)
  localBoundingBox   -81..81 x -81..81 x about -22..22   (162 m square)
  tilesData[25]      worldNavigationTileData: tileX, tileY, tileIndex, bufferIndex,
                     agentSize, tileRef (int64 max = unset), offMeshConnections,
                     activeVariantIDs, allVariantIDs
  tileBuffers[25]    DataBuffer, one Detour tile each
```

- Tiles are 32.4 m on a fixed world grid: tile min x = tileX * 32.4, min y = tileY * 32.4.
- A resource is a 5x5 block of tiles: node `navNode_5_-44` -> world 810, -7128 (5 * 162, -44 * 162).
- Detour is Y-up, so vectors in the buffer are (x, height, y) in game terms.

## Tile buffer layout (little-endian)

| Order | WolvenKit name | Detour | Size each |
|---|---|---|---|
| header | `TilesBufferHeader` (60 bytes) | `dtMeshHeader` part 1 | |
| | `vand` | `magic` 'DNAV' | u32 |
| | `uk1` | `version` | u32 |
| | `tileX`, `tileY` | `x`, `y` | u32 each |
| | `uk2` | `layer` | u32 |
| | `uk3` | `userId` | u32 |
| | `count1` | `polyCount` | u32 |
| | `count2` | `vertCount` | u32 |
| | `count3` | `maxLinkCount` | u32 |
| | `count4` | `detailMeshCount` | u32 |
| | `count5` | `detailVertCount` | u32 |
| | `count6` | `detailTriCount` | u32 |
| | `count7` | `bvNodeCount` | u32 |
| | `count8` | `offMeshConCount` | u32 |
| | `uk4` | `offMeshBase` | u32 |
| | `Uk1` (1.8, 0.3, 0.6) | `walkableHeight`, `walkableRadius`, `walkableClimb` | 3 x f32 |
| | `Min`, `Max` | `bmin`, `bmax` | 3 x f32 each |
| | `Uk2` (10) | `bvQuantFactor` = 1 / cell size, so cell size 0.1 m | f32 |
| 1 | `Vertices` | `verts` | 12 |
| 2 | `FaceInfo` | `dtPoly`: `firstLink` u32 (`Zero`), `verts[3]` u16 (`Indices`), `neis[3]` u16 (`ConnectedFaces`), `flags` u16 (`Three`), `vertCount` u8 (`NumIndices`), `areaAndtype` u8 (`Bits`) | 20 |
| 3 | `Zeros` | `dtLink` (empty in the file, filled at load) | 16 |
| 4 | `Indices` | `dtPolyDetail`: `vertBase` u32, `triBase` u32 (`Index`), `vertCount` u8 + `triCount` u8 + pad (`Uk2`, 256 = 0 verts, 1 tri) | 12 |
| 5 | `Uk3` | `detailVerts` | 12 |
| 6 | `Flags` | `detailTris`: v0, v1, v2, edge flags as 4 bytes (352452864 = 00 01 02 15) | 4 |
| 7 | `Info` | `dtBVNode`: `bmin[3]`, `bmax[3]` u16 (WolvenKit splits each into two signed bytes), `i` i32 (negative = escape) | 16 |
| 8 | `Uk4` | `dtOffMeshConnection`: `pos[6]` f32, `rad` f32, `poly` u16, `flags` u8, `side` u8, `userId` **u64** (stock Detour's `userId` is u32, hence 4 bytes more; see [Off-mesh connections](#off-mesh-connections)) | 40 |

### Neighbours (`neis`)

As in Detour: 0 = wall; n = internal neighbour face n-1; with bit 0x8000 set
(WolvenKit's `Bit`) the edge is a portal to the next tile and the low bits are
the side (0 = +x, 2 = +y, 4 = -x, 6 = -y). Example, tile 0 face 0:
edges `2/True` (portal, +y side), `0/True` (portal, +x side), `2/False` (face 1).

### Off-mesh connections

The 40-byte record is stock Detour's with `userId` widened to u64:

| Offset | Field | Type | Seen in shipped tiles |
|---|---|---|---|
| 0 | `pos[6]` | f32 | start, end (Detour order: x, height, y) |
| 24 | `rad` | f32 | almost always 1.0 |
| 28 | `poly` | u16 | the link's own off-mesh polygon (`offMeshBase + i`) |
| 30 | `flags` | u8 | 1 = `DT_OFFMESH_CON_BIDIR`, 0 = one way (always equals the sector's `directions[i]`) |
| 31 | `side` | u8 | 0xFF = end inside the tile, otherwise 0..7 = neighbour side |
| 32 | `userId` | u64 | the owning node's `worldGlobalNodeID` hash (natural alignment, no padding) |

`tilesData[i].offMeshConnections` (`worldOffMeshConnectionsData`) holds the
`dtNavMeshCreateParams` off-mesh inputs for that tile, as parallel arrays:
`verts` (6 floats per link), `radii`, `flags` (u16), `areas` (u8), `directions` (u8),
`ids` (u64), `tagIntervals` (2 x u16 per link), plus two arrays that aren't in Detour:

- `globalNodeIDs` (`worldGlobalNodeID`): `globalNodeIDs[i].hash == ids[i]`, and the
  tile record's `userId` is the same value. This held for every one of the 118,082
  Human off-mesh links in the game's navigation sectors (see [Corpus](#corpus)).
- `userData` (`handle:worldOffMeshUserData`), pointing to exports in the same sector:
  - `worldOffMeshUserData`: no properties.
  - `worldOffMeshSmartObjectUserData`: `nodeTransform` (WorldTransform of the owning
    node), `localSpaceTrajectoryStartPoint` / `EndPoint`, `smartObjectDefinition` ->
    `gameSmartObjectDefinition.resource` (e.g. `base\gameplay\smart_objects\vault_100cm_sprint.smartobject`),
    and `type` (`worldOffMeshConnectionType`).

`areas[i]` / `flags[i]` match the area and flags of the link's off-mesh polygon in
the tile. Poly `flags` is a bitfield (u16); only bits 0-2 are ever set. Area follows
the kind of link (Human tiles, all shipped sectors):

| Off-mesh poly area | Poly flag bits | userData | Links |
|---|---|---|---|
| 12 | none (148 links: 0+1) | SmartObject, type `Jump` (vaults etc.; 139 plain) | 88,280 |
| 10 | 0+1 (97 links: none) | plain | 14,994 |
| 3 | 0+1 (927 links: none) | plain | 9,895 |
| 11 | none (1 link: 0+1) | SmartObject, type `Ladder` (2 plain) | 2,720 |
| 16, 17 | 0+1 or none | plain | 1,412 |
| 14 | 1 | SmartObject, type `Elevator` (2 plain) | 781 |

Smart-object jumps and ladders carry no flag bits, so a stock `dtQueryFilter`
(`(flags & includeFlags) != 0`) would never pass them; the game presumably uses its
own filter or traverses them through the smart object. A custom ladder/vault link
likely needs a matching `worldOffMeshSmartObjectUserData` and a `globalNodeID` /
`userId` of a node that owns the smart object; not yet tested.

### Poly areas, types and flags

`areaAndtype` keeps Detour's packing (area = low 6 bits, type = top 2 bits). Ground
polygons in shipped Human tiles:

| Type | Areas (flag bits) | Polys |
|---|---|---|
| 0 (ground) | 1, 3, 4, 5, 15 (bits 0+1); 2 (bit 1 only); 16 (bit 2 only) | 13,224,868 |
| 1 (off-mesh) | see above; always 2 verts | 118,082 |
| 2 (**not in stock Detour**) | 1, 3, 4, 5, 15 (bits 0+1); 2 (bit 1 only); 16 (bit 2 only) | 911,123 |

Areas 2 and 16 are the only ground areas without bits 0+1. Type 2 shows up mostly on
area 4 and its neighbours in continuous strips along some roads, and touches walls far
less often than type 0 (21% of polys vs 60%, in a sample of the base-game copies). What it means to the AI is open.

Every shipped tile header has `version` 8, `layer` 0 and `userId` 0.

### Corpus

The counts above cover every Human tile in every navigation sector listed by the live
`base\worlds\03_night_city\_compiled\default\blocks\all.streamingblock` (patch 2.x):
3,846 sectors, 211,342 tiles. The live block comes from `ep1_1_nightcity.archive`, and
it overrides the copy in `basegame_3_nightcity.archive`. The EP1 copy lists 44 more
navigation sectors and 9 fewer. EP1 also ships its own copy of 3,802 of the
navigation sectors themselves, so read from the EP1 archives first. The base copies
have quite different counts.

### Worked example: resource `navigation_5_-44_0`, tile 0

- 4 verts: (810, 293.6, -7095.6), (842.4, 296.9, -7095.6), (842.4, 284.6, -7128), (810, 284, -7128),
  one sloped square over the whole tile, split into 2 triangles.
- BV nodes `i`: -3 (root, escape 3), 1, 0; 4 slots reserved (2 per face, Detour's default).
- BV root bounds dequantised: bmin (0, 150, 0), bmax (324, 279, 324) in 0.1 m cells.

## What this means for custom navmesh

- Recast (Detour's builder) can generate these tiles from geometry with the game's
  settings: agent 1.8 / 0.3 / 0.6, cell size 0.1, 32.4 m tiles, 3 verts per poly,
  64-bit refs. Then patch the off-mesh record to 40 bytes.
- WolvenKit 9.1.0 has a **reader** for these buffers but no writer registered, so a
  tool would write the tile bytes itself and wrap them in a `.navmesh` resource.

## Open questions

1. ~~The extra 4 bytes in off-mesh connections, and what `tilesData.offMeshConnections` holds.~~
   Answered above: `userId` is u64 (the owning node's `worldGlobalNodeID`); the
   struct holds the Detour off-mesh params plus `globalNodeIDs` and `userData`.
   Still open: what `tagIntervals` mean, and whether the game checks the node exists.
2. ~~What `version` (`uk1`) and `userId` (`uk3`) are in shipped tiles.~~ Always 8 and 0.
3. `flags` and `areaAndtype` meanings: values seen are listed above (off-mesh areas
   follow the link type: 11 Ladder, 12 Jump, 14 Elevator). Still open: what ground
   areas 1/2/3/4/5/15/16, flag bits 0-2 and poly type 2 mean to the AI.
4. Whether the game loads an extra navigation sector + resource added by ArchiveXL,
   and whether tiles must line up with neighbours (portals) or can stand alone.
5. The second agent size resource (`_1`) per node.
