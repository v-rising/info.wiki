Type: ProjectM.Tiles.BakedPlacementTiles:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: Data
		Type: Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas2dArray`1<ProjectM.PlacementData>>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Tile
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Rotation
		Type: ProjectM.Tiles.TileRotation
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x14
		Has Default: False
