Type: ProjectM.GameplayConditionGroupData_Editor_Parent:
	Base Class: 
		System.Object

	Interfaces:

	Field: RootGroup
		Type: ProjectM.GameplayConditionGroupData_Editor
		Offset in Defining Type: 0x10
		Has Default: False

	Field: SubConditionGroups
		Type: ProjectM.GameplayConditionGroupData_Editor[]
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0189B220
		Ram Offset 0x18189be20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0189B0A0
		Ram Offset 0x18189bca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conditionGroupBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.GameplayConditionGroup>
			Default Value: 
		Parameter 1:
			Name: conditionBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition>
			Default Value: 
		Parameter 2:
			Name: sharedConditionsReference
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.SharedGameplayConditionReference>
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0189B1C0
		Ram Offset 0x18189bdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conditionGroupBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.GameplayConditionGroup>
			Default Value: 
		Parameter 1:
			Name: conditionBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition>
			Default Value: 
		Parameter 2:
			Name: sharedConditionsReference
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.SharedGameplayConditionReference>
			Default Value: 
		Parameter 3:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0189B4A0
		Ram Offset 0x18189c0a0
		Virtual Method Slot: 65535
