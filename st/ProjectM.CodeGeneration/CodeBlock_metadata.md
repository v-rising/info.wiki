Type: ProjectM.CodeGeneration.CodeBlock:
	Base Class: 
		System.Object

	Interfaces:
		ProjectM.CodeGeneration.ICodePart

	Field: Header
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Indent
		Type: ProjectM.CodeGeneration.Indent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Body
		Type: ProjectM.CodeGeneration.CodeSegment
		Offset in Defining Type: 0x20
		Has Default: False

	Field: BlockType
		Type: ProjectM.CodeGeneration.BlockType
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04527020
		Ram Offset 0x184527c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: indent
			Type: ProjectM.CodeGeneration.Indent
			Default Value: 
		Parameter 1:
			Name: header
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: blockType
			Type: ProjectM.CodeGeneration.BlockType
			Default Value: 
	Method: SubBlock:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeBlock
		File Offset 0x045268E0
		Ram Offset 0x1845274e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: header
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: blockType
			Type: ProjectM.CodeGeneration.BlockType
			Default Value: 0
	Method: SubSegment:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeSegment
		File Offset 0x045269F0
		Ram Offset 0x1845275f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newLine
			Type: System.Boolean
			Default Value: True
	Method: SubTemplate:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplate
		File Offset 0x04526B50
		Ram Offset 0x184527750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceTemplate
			Type: ProjectM.CodeGeneration.CodeTemplateSource
			Default Value: 
		Parameter 1:
			Name: templateData
			Type: ProjectM.CodeGeneration.CodeTemplateData
			Default Value: 
		Parameter 2:
			Name: newLine
			Type: System.Boolean
			Default Value: True
	Method: SubTemplate:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplate
		File Offset 0x04526A10
		Ram Offset 0x184527610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceTemplate
			Type: ProjectM.CodeGeneration.CodeTemplateSource
			Default Value: 
		Parameter 1:
			Name: subTemplateId
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: templateData
			Type: ProjectM.CodeGeneration.CodeTemplateData
			Default Value: 
		Parameter 3:
			Name: newLine
			Type: System.Boolean
			Default Value: True
	Method: Text:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04526C90
		Ram Offset 0x184527890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: NewLine:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x045267E0
		Ram Offset 0x1845273e0
		Virtual Method Slot: 65535

	Method: NewLineIfNotEmpty:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04526750
		Ram Offset 0x184527350
		Virtual Method Slot: 65535

	Method: Row:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x045268C0
		Ram Offset 0x1845274c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: row
			Type: System.String
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04526870
		Ram Offset 0x184527470
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04526D80
		Ram Offset 0x184527980
		Virtual Method Slot: 3
