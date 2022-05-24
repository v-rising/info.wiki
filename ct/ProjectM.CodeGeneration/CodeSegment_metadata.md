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
		File Offset 0x05E6E540
		Ram Offset 0x185e6f740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: indent
			Type: ProjectM.CodeGeneration.Indent
			Default Value: 
	Method: SubBlock:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeBlock
		File Offset 0x05E6DEE0
		Ram Offset 0x185e6f0e0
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
		File Offset 0x05E6DFE0
		Ram Offset 0x185e6f1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newLine
			Type: System.Boolean
			Default Value: True
	Method: SubTemplate:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplate
		File Offset 0x05E6E210
		Ram Offset 0x185e6f410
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
		File Offset 0x05E6E0D0
		Ram Offset 0x185e6f2d0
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
		File Offset 0x05E6E340
		Ram Offset 0x185e6f540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: NewLine:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E6DD20
		Ram Offset 0x185e6ef20
		Virtual Method Slot: 65535

	Method: NewLineIfNotEmpty:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E6DCA0
		Ram Offset 0x185e6eea0
		Virtual Method Slot: 65535

	Method: Row:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E6DDF0
		Ram Offset 0x185e6eff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: row
			Type: System.String
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E6DDA0
		Ram Offset 0x185e6efa0
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E6E430
		Ram Offset 0x185e6f630
		Virtual Method Slot: 3
