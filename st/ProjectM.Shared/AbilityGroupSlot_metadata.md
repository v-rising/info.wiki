Type: ProjectM.AbilityGroupSlot:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.AbilityGroupSlot/DirtyTag

	Field: AbilityBar
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: GroupGuid
		Type: ProjectM.ModifiablePrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: SlotId
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: StateEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: PreviousStateEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CopyCooldown
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x34
		Has Default: False
