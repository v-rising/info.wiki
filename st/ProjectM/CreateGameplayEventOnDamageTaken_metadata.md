Type: ProjectM.CreateGameplayEventOnDamageTaken:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: EventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ConditionIndex
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Source
		Type: ProjectM.DamageTakenTarget
		Offset in Defining Type: 0xC
		Has Default: False

	Field: IncludeDoTs
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False
