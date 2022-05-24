Type: ProjectM.AbilityBar_Server:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: HandledClientInterruptCounter
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: HandledServerInterruptCounter
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ClientInterruptCounter
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ClientCastStartedCounter
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ClientCastGroup
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x10
		Has Default: False
