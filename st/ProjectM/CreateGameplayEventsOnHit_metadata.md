Type: ProjectM.CreateGameplayEventsOnHit:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: EventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: HitGroup
		Type: ProjectM.HitGroup
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ConditionIndex
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False
