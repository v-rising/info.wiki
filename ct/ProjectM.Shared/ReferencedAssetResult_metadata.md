Type: ProjectM.ReferencedAssetResult:
	Base Class: 
		System.Object

	Interfaces:

	Field: Issues
		Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ReferencedAssets
		Type: System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency>
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BDA870
		Ram Offset 0x182bdba70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: trackIssues
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: trackReferences
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: customIssuesList
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
		Parameter 3:
			Name: customReferencedAssetsList
			Type: System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency>
			Default Value: 
	Method: ResetLists:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BDA800
		Ram Offset 0x182bdba00
		Virtual Method Slot: 65535
