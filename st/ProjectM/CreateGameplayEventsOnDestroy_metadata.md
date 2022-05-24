Type: ProjectM.CreateGameplayEventsOnDestroy:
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

	Field: SpecificDestroyReason
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Field: DestroyReason
		Type: ProjectM.DestroyReason
		Offset in Defining Type: 0xD
		Has Default: False
