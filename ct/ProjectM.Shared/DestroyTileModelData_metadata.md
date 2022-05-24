Type: ProjectM.CastleBuilding.Placement.DestroyTileModelData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: EntityToDestroy
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: DestroyReason
		Type: ProjectM.CastleBuilding.Placement.TileModelDestroyReason
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ShouldDismantle
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Field: EntityCausedDestruction
		Type: System.Nullable`1<ProjectM.CastleBuilding.Placement.PlacementEntityId>
		Offset in Defining Type: 0x10
		Has Default: False
