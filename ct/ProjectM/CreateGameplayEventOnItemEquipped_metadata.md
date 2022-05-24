Type: ProjectM.CreateGameplayEventOnItemEquipped:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: EventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EquipmentType
		Type: ProjectM.EquipmentType
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ConditionIndex
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Source
		Type: ProjectM.ItemEquipTarget
		Offset in Defining Type: 0x10
		Has Default: False

	Field: TriggerOnUnEquip
		Type: System.Boolean
		Offset in Defining Type: 0x14
		Has Default: False
