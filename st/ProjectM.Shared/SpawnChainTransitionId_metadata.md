Type: ProjectM.SpawnChainTransitionId:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.ContentTesting.IScriptableObjectContentTest

	Field: Id
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Method: ProjectM.ContentTesting.IScriptableObjectContentTest.get_TestGroups:
		Accessibility: Private
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 4

	Method: ProjectM.ContentTesting.IScriptableObjectContentTest.Test:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BD62A0
		Ram Offset 0x180bd6ea0
		Virtual Method Slot: 5

		Parameter 0:
			Name: context
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.ScriptableObject>
			Default Value: 
		Parameter 1:
			Name: outIssues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
