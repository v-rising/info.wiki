Type: ProjectM.CodeGeneration.CodeFile:
	Base Class: 
		System.Object

	Interfaces:

	Field: _CodeTemplate
		Type: ProjectM.CodeGeneration.CodeTemplate
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _TargetPath
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Method: FromTemplate:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeFile
		File Offset 0x05E6B9B0
		Ram Offset 0x185e6cbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: sourceTemplate
			Type: ProjectM.CodeGeneration.CodeTemplateSource
			Default Value: 
		Parameter 2:
			Name: subTemplateId
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: templateData
			Type: ProjectM.CodeGeneration.CodeTemplateData
			Default Value: 
	Method: FromTemplateFile:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeFile
		File Offset 0x05E6B890
		Ram Offset 0x185e6ca90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: templatePath
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: templateData
			Type: ProjectM.CodeGeneration.CodeTemplateData
			Default Value: 
	Method: FromTemplateText:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeFile
		File Offset 0x05E6B920
		Ram Offset 0x185e6cb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: templateText
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: templateData
			Type: ProjectM.CodeGeneration.CodeTemplateData
			Default Value: 
	Method: FromCodeFile:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeFile
		File Offset 0x05E6B800
		Ram Offset 0x185e6ca00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: templateData
			Type: ProjectM.CodeGeneration.CodeTemplateData
			Default Value: 
	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F16790
		Ram Offset 0x180f17990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: codeTemplate
			Type: ProjectM.CodeGeneration.CodeTemplate
			Default Value: 
	Method: Save:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E6BCD0
		Ram Offset 0x185e6ced0
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01257B50
		Ram Offset 0x181258d50
		Virtual Method Slot: 3

	Method: TemplateSegment:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeSegment
		File Offset 0x05E6BE50
		Ram Offset 0x185e6d050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: templateName
			Type: System.String
			Default Value: 
	Method: TemplateBlock:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeBlock
		File Offset 0x05E6BD00
		Ram Offset 0x185e6cf00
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
		File Offset 0x05E6B5F0
		Ram Offset 0x185e6c7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.String
			Default Value: 
	Method: Inject:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeInject
		File Offset 0x05E6BBC0
		Ram Offset 0x185e6cdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.String
			Default Value: 
	Method: InjectUsings:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeUsings
		File Offset 0x05E6BA60
		Ram Offset 0x185e6cc60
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
		File Offset 0x05E6B610
		Ram Offset 0x185e6c810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.String
			Default Value: 
	Method: TemplateList:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplateList
		File Offset 0x05E6BE30
		Ram Offset 0x185e6d030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: subTemplateId
			Type: System.String
			Default Value: 
	Method: TemplateText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E6BF70
		Ram Offset 0x185e6d170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: templateName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: text
			Type: System.String
			Default Value: 