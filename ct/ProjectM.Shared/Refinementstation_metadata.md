Type: ProjectM.Refinementstation:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: InputInventoryEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OutputInventoryEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Active
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CurrentRecipeGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Progress
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Status
		Type: ProjectM.RefinementStatus
		Offset in Defining Type: 0x24
		Has Default: False

	Field: IsWorking
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: InventoryPrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: ActiveSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x30
		Has Default: False

	Field: InactiveSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x34
		Has Default: False

	Field: ActiveSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x38
		Has Default: False

	Field: InactiveSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x40
		Has Default: False
