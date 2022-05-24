Type: ProjectM.CastleBuilding.Placement.CreateTileModelData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Prefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Translation
		Type: Unity.Transforms.Translation
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Rotation
		Type: Unity.Transforms.Rotation
		Offset in Defining Type: 0x14
		Has Default: False

	Field: CastleArea
		Type: ProjectM.CastleBuilding.CastleArea
		Offset in Defining Type: 0x24
		Has Default: False

	Field: FromTransformedEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x44
		Has Default: False

	Field: LocalBounds
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: WorldBounds
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: MatchingFlags
		Type: ProjectM.Tiles.PlacementTypeData
		Offset in Defining Type: 0x70
		Has Default: False

	Field: AllExistingFlags
		Type: ProjectM.Tiles.PlacementTypeData
		Offset in Defining Type: 0x90
		Has Default: False

	Field: CastleHeartConnection
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xB0
		Has Default: False
