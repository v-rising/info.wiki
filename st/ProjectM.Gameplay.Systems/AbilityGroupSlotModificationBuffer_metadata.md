Type: ProjectM.AbilityGroupSlotModificationBuffer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ModificationId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x8
		Has Default: False

	Field: CopyCooldownModificationId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0xC
		Has Default: False

	Field: NewAbilityGroup
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CopyCooldown
		Type: System.Boolean
		Offset in Defining Type: 0x14
		Has Default: False

	Field: Priority
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Slot
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ConditionId
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ConditionTarget
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x24
		Has Default: False
