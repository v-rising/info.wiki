Type: ProjectM.CreateGameplayEventsOnDirectionalShieldTrigger:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: EventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Filter
		Type: ProjectM.DirectionalShieldFilter
		Offset in Defining Type: 0x8
		Has Default: False

	Field: DestroySpell
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False
