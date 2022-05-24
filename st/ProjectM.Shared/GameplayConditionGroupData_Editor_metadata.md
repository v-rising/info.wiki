Type: ProjectM.GameplayConditionGroupData_Editor:
	Base Class: 
		System.Object

	Interfaces:

	Field: LogicGate
		Type: ProjectM.ConditionalGroupLogicGate
		Offset in Defining Type: 0x10
		Has Default: False

	Field: SubGroupsIndexes
		Type: System.Int32[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Conditions
		Type: ProjectM.GameplayConditionComponentData_Editor[]
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SharedConditionals
		Type: ProjectM.ConditionalSharedAsset[]
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0189AFA0
		Ram Offset 0x18189bba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parent
			Type: ProjectM.GameplayConditionGroupData_Editor_Parent
			Default Value: 
		Parameter 1:
			Name: conditionGroupBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.GameplayConditionGroup>
			Default Value: 
		Parameter 2:
			Name: conditionBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition>
			Default Value: 
		Parameter 3:
			Name: sharedConditionsReference
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.SharedGameplayConditionReference>
			Default Value: 
	Method: ConvertContent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0189A9D0
		Ram Offset 0x18189b5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parent
			Type: ProjectM.GameplayConditionGroupData_Editor_Parent
			Default Value: 
		Parameter 1:
			Name: conditionGroupBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.GameplayConditionGroup>
			Default Value: 
		Parameter 2:
			Name: conditionBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition>
			Default Value: 
		Parameter 3:
			Name: sharedConditionsReference
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.SharedGameplayConditionReference>
			Default Value: 
		Parameter 4:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
