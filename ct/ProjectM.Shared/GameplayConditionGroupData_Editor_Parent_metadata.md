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
		File Offset 0x033C1B00
		Ram Offset 0x1833c2d00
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
		File Offset 0x033C1980
		Ram Offset 0x1833c2b80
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
		File Offset 0x033C1AA0
		Ram Offset 0x1833c2ca0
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
		File Offset 0x033C1D80
		Ram Offset 0x1833c2f80
		Virtual Method Slot: 65535
