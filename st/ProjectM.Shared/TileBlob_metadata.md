Type: ProjectM.TileBlob:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: LocalBounds
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PivotSettings
		Type: ProjectM.TilePivotSettings
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Layer
		Type: ProjectM.Tiles.TileModelLayerEnum
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: TileGridSnapType
		Type: ProjectM.TileSnapType
		Offset in Defining Type: 0x1D
		Has Default: False

	Field: TileTypes
		Type: ProjectM.TileType
		Offset in Defining Type: 0x1E
		Has Default: False

	Field: HeightPlacementConfig
		Type: System.Nullable`1<ProjectM.HeightPlacementConfig>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CollisionTiles
		Type: ProjectM.Tiles.TileDatas`1<ProjectM.CollisionData>
		Offset in Defining Type: 0x44
		Has Default: False

	Field: PlacementTiles
		Type: ProjectM.Tiles.TileDatas2dArray`1<ProjectM.PlacementData>
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: SurfaceFluffTiles
		Type: ProjectM.Tiles.TileDatas`1<ProjectM.SurfaceFluffData>
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: PathfindingTiles
		Type: ProjectM.Tiles.TileDatas`1<ProjectM.PathfindingTileData>
		Offset in Defining Type: 0x74
		Has Default: False

	Field: LineOfSightTiles
		Type: ProjectM.Tiles.TileDatas`1<ProjectM.LineOfSightTileData>
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: GameplayHeightTiles
		Type: ProjectM.Tiles.TileDatas`1<ProjectM.TileHeightData>
		Offset in Defining Type: 0x84
		Has Default: False

	Field: TerrainHeightTiles
		Type: ProjectM.Tiles.TileDatas`1<ProjectM.TileHeightData>
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: CastleAreaTiles
		Type: ProjectM.Tiles.TileDatas`1<ProjectM.CastleAreaTileData>
		Offset in Defining Type: 0x94
		Has Default: False
