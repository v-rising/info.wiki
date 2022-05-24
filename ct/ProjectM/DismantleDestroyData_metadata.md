Type: ProjectM.DismantleDestroyData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: DismantleDestroyTime
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SkipDismantleTimeIfReplaced
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Field: WasDismantled
		Type: System.Boolean
		Offset in Defining Type: 0x5
		Has Default: False

	Field: DismantleSequenceInstance
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x8
		Has Default: False
