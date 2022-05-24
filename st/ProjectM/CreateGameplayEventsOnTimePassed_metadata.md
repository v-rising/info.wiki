Type: ProjectM.CreateGameplayEventsOnTimePassed:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: EventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Target
		Type: ProjectM.GameplayEventTarget
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Duration
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Time
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False
