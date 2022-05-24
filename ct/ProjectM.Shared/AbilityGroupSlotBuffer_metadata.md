Type: ProjectM.AbilityGroupSlotBuffer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: BaseAbilityGroupOnSlot
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ShowOnBar
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Field: GroupSlotEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_IsSlotEntityInitialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027A8B80
		Ram Offset 0x1827a9d80
		Virtual Method Slot: 65535
