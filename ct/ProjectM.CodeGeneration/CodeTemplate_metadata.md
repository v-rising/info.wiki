Type: ProjectM.CodeGeneration.CodeTemplate:
	Base Class: 
		System.Object

	Interfaces:
		ProjectM.CodeGeneration.ICodePart

	Nested Types:
		ProjectM.CodeGeneration.CodeTemplate/<>c

	Field: _BaseText
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Indent
		Type: ProjectM.CodeGeneration.Indent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TemplateParts
		Type: System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: FromFile:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplate
		File Offset 0x05E6F930
		Ram Offset 0x185e70b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: templatePath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: templateData
			Type: ProjectM.CodeGeneration.CodeTemplateData
			Default Value: 
	Method: FromText:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplate
		File Offset 0x05E6FA70
		Ram Offset 0x185e70c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: templateData
			Type: ProjectM.CodeGeneration.CodeTemplateData
			Default Value: 
	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E70A30
		Ram Offset 0x185e71c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: indent
			Type: ProjectM.CodeGeneration.Indent
			Default Value: 
		Parameter 2:
			Name: templateData
			Type: ProjectM.CodeGeneration.CodeTemplateData
			Default Value: 
	Method: TemplateSegment:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeSegment
		File Offset 0x05E703F0
		Ram Offset 0x185e715f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: templateName
			Type: System.String
			Default Value: 
	Method: TemplateBlock:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeBlock
		File Offset 0x05E70000
		Ram Offset 0x185e71200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: templateName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: blockHeader
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: blockType
			Type: ProjectM.CodeGeneration.BlockType
			Default Value: 0
	Method: Detect:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeDetect
		File Offset 0x05E6F580
		Ram Offset 0x185e70780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.String
			Default Value: 
	Method: Inject:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeInject
		File Offset 0x05E6FC90
		Ram Offset 0x185e70e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.String
			Default Value: 
	Method: InjectUsings:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeUsings
		File Offset 0x05E6FB30
		Ram Offset 0x185e70d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseUsingsId
			Type: System.String
			Default Value: Usings
		Parameter 1:
			Name: additionalUsingsId
			Type: System.String
			Default Value: AdditionalUsings
	Method: Fields:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeFields
		File Offset 0x05E6F750
		Ram Offset 0x185e70950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.String
			Default Value: 
	Method: TemplateList:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplateList
		File Offset 0x05E70130
		Ram Offset 0x185e71330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: subTemplateId
			Type: System.String
			Default Value: 
	Method: SubTemplate:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplate
		File Offset 0x05E6FF40
		Ram Offset 0x185e71140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceTemplate
			Type: ProjectM.CodeGeneration.CodeTemplateSource
			Default Value: 
		Parameter 1:
			Name: replaceId
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: templateData
			Type: ProjectM.CodeGeneration.CodeTemplateData
			Default Value: 
	Method: SubTemplate:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplate
		File Offset 0x05E6FE70
		Ram Offset 0x185e71070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceTemplate
			Type: ProjectM.CodeGeneration.CodeTemplateSource
			Default Value: 
		Parameter 1:
			Name: replaceId
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: subTemplateId
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: templateData
			Type: ProjectM.CodeGeneration.CodeTemplateData
			Default Value: 
	Method: TemplateText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E70500
		Ram Offset 0x185e71700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: templateName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: text
			Type: System.String
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E70630
		Ram Offset 0x185e71830
		Virtual Method Slot: 3

	Method: RemoveNewLineBefore:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x05E6FDA0
		Ram Offset 0x185e70fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fullCode
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: currentIndex
			Type: System.Int32
			Default Value: 