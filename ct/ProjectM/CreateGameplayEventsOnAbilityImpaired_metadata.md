Type: ProjectM.CreateGameplayEventsOnAbilityImpaired:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: PreviousIsImpaired
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Source
		Type: ProjectM.GameplayEventTarget
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Target
		Type: ProjectM.GameplayEventTarget
		Offset in Defining Type: 0x10
		Has Default: False
