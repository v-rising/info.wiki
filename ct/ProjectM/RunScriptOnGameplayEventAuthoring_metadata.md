Type: ProjectM.RunScriptOnGameplayEventAuthoring:
	Base Class: 
		ProjectM.OnGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.ContentTesting.IGameObjectContentTest

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ScriptReference
		Type: ProjectM.ScriptReference_Editor
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025CA2E0
		Ram Offset 0x1825cb4e0
		Virtual Method Slot: 9

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: get_TestGroups:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x00CFF610
		Ram Offset 0x180d00810
		Virtual Method Slot: 10

	Method: Test:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025CA4E0
		Ram Offset 0x1825cb6e0
		Virtual Method Slot: 11

		Parameter 0:
			Name: context
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: outIssues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
