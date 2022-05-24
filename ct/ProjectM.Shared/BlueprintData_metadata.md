Type: ProjectM.BlueprintData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Entity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Guid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: PlaceSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: InvalidPlaceSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x10
		Has Default: False

	Field: EditSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x14
		Has Default: False

	Field: InvalidEditSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BuildingSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: DismantledSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x20
		Has Default: False

	Field: DestroyedSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x24
		Has Default: False

	Field: RepairedSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DismantleFraction
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: FullDismantleTime
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: IsStartBlueprint
		Type: System.Boolean
		Offset in Defining Type: 0x34
		Has Default: False

	Field: IsInventoryItemBuilding
		Type: System.Boolean
		Offset in Defining Type: 0x35
		Has Default: False

	Field: ExitBuildModeWhenBuilt
		Type: System.Boolean
		Offset in Defining Type: 0x36
		Has Default: False

	Field: RequiresLineOfSight
		Type: System.Boolean
		Offset in Defining Type: 0x37
		Has Default: False

	Field: RequiresSuccessfullPathfinding
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False
