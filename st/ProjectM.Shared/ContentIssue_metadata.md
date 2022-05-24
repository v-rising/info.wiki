Type: ProjectM.ContentTesting.ContentIssue:
	Base Class: 
		System.Object

	Interfaces:

	Field: Title
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Asset
		Type: UnityEngine.Object
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Category
		Type: ProjectM.ContentTesting.IssueCategory
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Severity
		Type: ProjectM.ContentTesting.IssueSeverity
		Offset in Defining Type: 0x24
		Has Default: False

	Field: GoTo
		Type: System.Action
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Hotfixes
		Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentHotfix>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SubIssues
		Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013C83A0
		Ram Offset 0x1813c8fa0
		Virtual Method Slot: 65535

	Method: CreateError:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.ContentIssue
		File Offset 0x013C8170
		Ram Offset 0x1813c8d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: category
			Type: ProjectM.ContentTesting.IssueCategory
			Default Value: 
		Parameter 1:
			Name: title
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: asset
			Type: UnityEngine.Object
			Default Value: 
	Method: CreateWarning:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.ContentIssue
		File Offset 0x013C82E0
		Ram Offset 0x1813c8ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: category
			Type: ProjectM.ContentTesting.IssueCategory
			Default Value: 
		Parameter 1:
			Name: title
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: asset
			Type: UnityEngine.Object
			Default Value: 
	Method: CreateIssue:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.ContentIssue
		File Offset 0x013C81A0
		Ram Offset 0x1813c8da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: category
			Type: ProjectM.ContentTesting.IssueCategory
			Default Value: 
		Parameter 1:
			Name: severity
			Type: ProjectM.ContentTesting.IssueSeverity
			Default Value: 
		Parameter 2:
			Name: title
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: asset
			Type: UnityEngine.Object
			Default Value: 
	Method: SubIssue:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.ContentIssue
		File Offset 0x013C8310
		Ram Offset 0x1813c8f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: title
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: asset
			Type: UnityEngine.Object
			Default Value: 
	Method: AddHotfix:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C80B0
		Ram Offset 0x1813c8cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hotFixTitle
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: action
			Type: System.Action
			Default Value: 