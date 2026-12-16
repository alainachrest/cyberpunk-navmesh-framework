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
- A link's params are always listed in the `tilesData` row of the tile holding its
  record (the record sits in the tile containing the link's start). Links near a tile
  edge are **also listed in the rows of the neighbouring tiles** they can connect into:
  277 of 1,198 Human links in 18 sectors around Clouds, Japantown, had 1-3 such copies.
  A per-tile match therefore finds every link's params in its own tile, and reports the
  copies as params "matching no link" in the neighbours; they are expected.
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

## At runtime (observed in game)

Read from the running game's memory (read-only, `tools/read_links.py` in cp77-navmesh),
standing in Clouds, Japantown, with tiles (-21, 23) and (-22, 26) loaded. Two layers:
stock Detour, and a CDPR hash map on top of it.

### Detour: stock, links built at load

On disk every poly's `firstLink` is 0 and the links area (`maxLinkCount` x 16 bytes) is
all zero. At load the tile's data blob is used in place and Detour fills both:

- `dtLink` is 16 bytes: `ref` u64, `next` u32, `edge` u8, `side` u8, `bmin` u8, `bmax` u8.
  Each poly's links are a singly linked list (`firstLink` -> `next` -> ... ->
  0xFFFFFFFF), newest first.
- Poly refs are 64-bit: salt 16 bits | tile slot 28 bits | poly 20 bits
  (e.g. `0x1_00000d0_008fd`: salt 1, slot 208, poly 2301).
- `dtMeshTile` has the stock layout (104 bytes) in one contiguous `m_tiles` array:

| Offset | Field | Seen |
|---|---|---|
| 0 | `salt` u32 | 1 |
| 4 | `linksFreeList` u32 | e.g. 4612 |
| 8 | `header*` | blob + 0 |
| 16 | `polys*` | blob + 100 + 12 * vertCount |
| 24 | `verts*` | blob + 100 |
| 32 | `links*` | after the polys |
| 40-64 | `detailMeshes*`, `detailVerts*`, `detailTris*`, `bvTree*` | inside the blob |
| 72 | `offMeshCons*` | inside the blob |
| 80 | `data*` | blob + 0 |
| 88 | `dataSize` i32, `flags` i32 | 300,680, 0 |
| 96 | `next*` | null (no `m_posLookup` collision) |

- `m_posLookup` (the tile hash buckets) holds a pointer to each tile struct.
- **Off-mesh polys get two links:** edge 0 to the ground poly at the link's start
  (`side` 0xFF), edge 1 to the ground poly at its end. When the end lies in a neighbour
  tile, edge 1 points at that tile's slot, with `side` = the neighbour's side 0..7
  (`connectExtOffMeshLinks`). For example, tile (-21, 23) poly 2302 (plain, bidirectional, z 321):
  `link 4580 -> slot 183 poly 685 edge 1 side 6` and `link 4470 -> slot 208 poly 283 edge 0`.
- A link whose ends snap to no poly within its radius gets no links: the ladder
  15544939401750736563 (tile (-21, 23) poly 2301, start z 313.4, end in tile (-22, 23))
  had none while (-22, 23) was not scanned. Not yet checked from that tile's side.

### CDPR: a hash map from link id to poly

The engine keeps a RED4 `HashMap` keyed by the off-mesh **link id**, the same u64 as
`userId`, `ids[i]` and `globalNodeIDs[i].hash`, so it is a world node id. It maps the
node to its runtime off-mesh poly in O(1). Node entries are 48 bytes, stored densely in
off-mesh poly order (polys 2300, 2301, 2302 side by side), with a separate bucket table:

| Offset | Field | Seen |
|---|---|---|
| 0 | `next` u32 | 0xFFFFFFFF (no collision) |
| 4 | `hashedKey` u32 | **FNV-1a 32 over the id's 8 little-endian bytes** |
| 8 | key u64 | link id |
| 16 | u64 | the off-mesh poly's runtime ref (salt / slot / poly) |
| 24 | u64 | link id again |
| 32 | pointer | not identified |
| 40 | pointer | not identified |

Every link checked was registered, including the ladder with no Detour links.

## What this means for custom navmesh

- Recast (Detour's builder) can generate these tiles from geometry with the game's
  settings: agent 1.8 / 0.3 / 0.6, cell size 0.1, 32.4 m tiles, 3 verts per poly,
  64-bit refs. Then patch the off-mesh record to 40 bytes.
- WolvenKit 9.1.0 has a **reader** for these buffers but no writer registered, so a
  tool would write the tile bytes itself and wrap them in a `.navmesh` resource.
- Write `firstLink` = 0 and an all-zero links area sized by `maxLinkCount`: the game
  builds the links at load, as stock Detour does.
- An off-mesh link's ends must each land on a poly within its radius, or it gets no
  links. List links near a tile edge in the neighbouring tiles' `offMeshConnections`
  too, as shipped tiles do.
- Give each link a unique world node id: the engine registers links by that id.
  Whether a link with an unknown id still works is untested.

## Open questions

1. ~~The extra 4 bytes in off-mesh connections, and what `tilesData.offMeshConnections` holds.~~
   Answered above: `userId` is u64 (the owning node's `worldGlobalNodeID`); the
   struct holds the Detour off-mesh params plus `globalNodeIDs` and `userData`.
   Still open: what `tagIntervals` mean, and whether the game checks the node exists.
2. ~~What `version` (`uk1`) and `userId` (`uk3`) are in shipped tiles.~~ Always 8 and 0.
3. `flags` and `areaAndtype` meanings: values seen are listed above (off-mesh areas
   follow the link type: 11 Ladder, 12 Jump, 14 Elevator). Still open: what ground
   areas 1/2/3/4/5/15/16, flag bits 0-2 and poly type 2 mean to the AI.
4. ~~Whether the game loads an extra navigation sector + resource added by ArchiveXL.~~
   It does, on Detour layer 1 (README, results of 2 Nov 2026, tested in an isolated
   area). Still open: a mod tile over the game's tiles, joined to them by off-mesh links
   (a link end on a layer-0 poly, linked through side 0xFF).
5. The second agent size resource (`_1`) per node.
6. What the two pointers in the link-id hash map entries point at (smart object or
   user data are the guesses), and where the map's bucket table lives.
7. The query filters (`dtQueryFilter`: `areaCost[64]`, `includeFlags`, `excludeFlags`)
   the game passes to path searches: they would say directly what areas and flag bits
   mean to each kind of agent.
