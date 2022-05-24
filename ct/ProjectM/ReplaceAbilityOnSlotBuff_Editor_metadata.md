Type: ProjectM.ReplaceAbilityOnSlotBuff_Editor:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Target
		Type: ProjectM.ReplaceAbilityTarget
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Slot
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ReplaceGroupId
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x8
		Has Default: False

	Field: NewGroupId
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Priority
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: ProjectM.ReplaceAbilityOnSlotBuff
		File Offset 0x025C0F80
		Ram Offset 0x1825c2180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 