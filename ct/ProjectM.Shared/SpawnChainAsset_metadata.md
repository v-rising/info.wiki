Type: ProjectM.SpawnChainAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.ContentTesting.IScriptableObjectContentTest

	Field: Chain
		Type: ProjectM.SpawnChainAssetElement[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MainElement
		Type: ProjectM.SpawnChainAssetElement
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OnDestroyFallback
		Type: ProjectM.SpawnChainAssetElement
		Offset in Defining Type: 0x28
		Has Default: False

	Method: ProjectM.ContentTesting.IScriptableObjectContentTest.get_TestGroups:
		Accessibility: Private
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 4

	Method: ProjectM.ContentTesting.IScriptableObjectContentTest.Test:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022B6C20
		Ram Offset 0x1822b7e20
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
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535
