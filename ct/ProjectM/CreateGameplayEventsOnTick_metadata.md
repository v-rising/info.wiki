Type: ProjectM.CreateGameplayEventsOnTick:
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

	Field: TickInterval
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: TickTime
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: MaxTicks
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: CallScriptOnTick
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RandomTickOffset
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: RandomTickInterval
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False
