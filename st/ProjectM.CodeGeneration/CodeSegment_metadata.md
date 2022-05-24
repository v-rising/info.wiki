Type: ProjectM.CodeGeneration.CodeSegment:
	Base Class: 
		System.Object

	Interfaces:
		ProjectM.CodeGeneration.ICodePart

	Field: Indent
		Type: ProjectM.CodeGeneration.Indent
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Rows
		Type: System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart>
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0452AF10
		Ram Offset 0x18452bb10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: indent
			Type: ProjectM.CodeGeneration.Indent
			Default Value: 
	Method: SubBlock:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeBlock
		File Offset 0x0452A8B0
		Ram Offset 0x18452b4b0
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
		File Offset 0x0452A9B0
		Ram Offset 0x18452b5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newLine
			Type: System.Boolean
			Default Value: True
	Method: SubTemplate:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplate
		File Offset 0x0452ABE0
		Ram Offset 0x18452b7e0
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
		File Offset 0x0452AAA0
		Ram Offset 0x18452b6a0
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
		File Offset 0x0452AD10
		Ram Offset 0x18452b910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: NewLine:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0452A6F0
		Ram Offset 0x18452b2f0
		Virtual Method Slot: 65535

	Method: NewLineIfNotEmpty:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0452A670
		Ram Offset 0x18452b270
		Virtual Method Slot: 65535

	Method: Row:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0452A7C0
		Ram Offset 0x18452b3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: row
			Type: System.String
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0452A770
		Ram Offset 0x18452b370
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0452AE00
		Ram Offset 0x18452ba00
		Virtual Method Slot: 3
