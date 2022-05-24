Type: ProjectM.TransitionWhenInventoryIsEmpty:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: TransitionId
		Type: ProjectM.SpawnChainData/TransitionId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: WasEmpty
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HasSpawned
		Type: System.Boolean
		Offset in Defining Type: 0x21
		Has Default: False
