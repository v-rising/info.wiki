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
		File Offset 0x04528380
		Ram Offset 0x184528f80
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
		File Offset 0x04528260
		Ram Offset 0x184528e60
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
		File Offset 0x045282F0
		Ram Offset 0x184528ef0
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
		File Offset 0x045281D0
		Ram Offset 0x184528dd0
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
		File Offset 0x0268BC50
		Ram Offset 0x18268c850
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
		File Offset 0x045286A0
		Ram Offset 0x1845292a0
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01D339C0
		Ram Offset 0x181d345c0
		Virtual Method Slot: 3

	Method: TemplateSegment:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeSegment
		File Offset 0x04528820
		Ram Offset 0x184529420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: templateName
			Type: System.String
			Default Value: 
	Method: TemplateBlock:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeBlock
		File Offset 0x045286D0
		Ram Offset 0x1845292d0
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
		File Offset 0x04527FC0
		Ram Offset 0x184528bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.String
			Default Value: 
	Method: Inject:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeInject
		File Offset 0x04528590
		Ram Offset 0x184529190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.String
			Default Value: 
	Method: InjectUsings:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeUsings
		File Offset 0x04528430
		Ram Offset 0x184529030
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
		File Offset 0x04527FE0
		Ram Offset 0x184528be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.String
			Default Value: 
	Method: TemplateList:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplateList
		File Offset 0x04528800
		Ram Offset 0x184529400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: subTemplateId
			Type: System.String
			Default Value: 
	Method: TemplateText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04528940
		Ram Offset 0x184529540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: templateName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: text
			Type: System.String
			Default Value: 