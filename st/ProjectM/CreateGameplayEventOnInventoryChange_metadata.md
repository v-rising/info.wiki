Type: ProjectM.CreateGameplayEventOnInventoryChange:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: EventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TriggerMultipleTimes
		Type: System.Boolean
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ChangeType
		Type: ProjectM.InventoryChangeType
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Hash
		Type: System.Int64
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Triggered
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False
