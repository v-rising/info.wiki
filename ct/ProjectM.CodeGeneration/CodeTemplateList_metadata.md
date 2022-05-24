Type: ProjectM.CodeGeneration.CodeTemplateList:
	Base Class: 
		System.Object

	Interfaces:
		ProjectM.CodeGeneration.ICodePart

	Static Field: HeaderTemplate
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: FooterTemplate
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _Elements
		Type: System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeTemplate>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Indent
		Type: ProjectM.CodeGeneration.Indent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RowBreaksBetweenElements
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RowBreaksAfterFinalElement
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: <OriginalFullContents>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <OriginalInnerContents>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: get_OriginalFullContents:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_OriginalFullContents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_OriginalInnerContents:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: set_OriginalInnerContents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E6EF00
		Ram Offset 0x185e70100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fullTemplate
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: innerTemplate
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: indent
			Type: ProjectM.CodeGeneration.Indent
			Default Value: 
	Method: New:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplate
		File Offset 0x05E6EB60
		Ram Offset 0x185e6fd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: templateData
			Type: ProjectM.CodeGeneration.CodeTemplateData
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E6EBD0
		Ram Offset 0x185e6fdd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: template
			Type: ProjectM.CodeGeneration.CodeTemplate
			Default Value: 
	Method: Find:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplateList
		File Offset 0x05E6E990
		Ram Offset 0x185e6fb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: templateListId
			Type: System.String
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E6EC30
		Ram Offset 0x185e6fe30
		Virtual Method Slot: 3

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E6EE80
		Ram Offset 0x185e70080
		Virtual Method Slot: 65535
