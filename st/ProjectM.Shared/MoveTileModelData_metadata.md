Type: ProjectM.CastleBuilding.Placement.MoveTileModelData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: ExistingEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OldTranslation
		Type: Unity.Transforms.Translation
		Offset in Defining Type: 0x8
		Has Default: False

	Field: OldRotation
		Type: Unity.Transforms.Rotation
		Offset in Defining Type: 0x14
		Has Default: False

	Field: NewTranslation
		Type: Unity.Transforms.Translation
		Offset in Defining Type: 0x24
		Has Default: False

	Field: NewRotation
		Type: Unity.Transforms.Rotation
		Offset in Defining Type: 0x30
		Has Default: False

	Field: LocalBounds
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x40
		Has Default: False

	Field: WorldBounds
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x50
		Has Default: False

	Field: MatchingFlags
		Type: ProjectM.Tiles.PlacementTypeData
		Offset in Defining Type: 0x60
		Has Default: False

	Field: AllExistingFlags
		Type: ProjectM.Tiles.PlacementTypeData
		Offset in Defining Type: 0x80
		Has Default: False
