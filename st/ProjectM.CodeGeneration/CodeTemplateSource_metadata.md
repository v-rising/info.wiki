Type: ProjectM.CodeGeneration.CodeTemplateSource:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: HeaderTemplate
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: FooterTemplate
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _BaseText
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Method: FromFile:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplateSource
		File Offset 0x0452B9A0
		Ram Offset 0x18452c5a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: templatePath
			Type: System.String
			Default Value: 
	Method: FromText:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplateSource
		File Offset 0x0452BA90
		Ram Offset 0x18452c690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseText
			Type: System.String
			Default Value: 
	Method: TryFindSubTemplate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0452BD90
		Ram Offset 0x18452c990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: subTemplateId
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: subTemplate
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: indent
			Type: ProjectM.CodeGeneration.Indent
			Default Value: 
	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BDCD60
		Ram Offset 0x180bdd960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseText
			Type: System.String
			Default Value: 
	Method: Instansiate:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplate
		File Offset 0x0452BD80
		Ram Offset 0x18452c980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: templateData
			Type: ProjectM.CodeGeneration.CodeTemplateData
			Default Value: 
	Method: Instansiate:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplate
		File Offset 0x0452BAF0
		Ram Offset 0x18452c6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: subTemplateId
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: templateData
			Type: ProjectM.CodeGeneration.CodeTemplateData
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0452BED0
		Ram Offset 0x18452cad0
		Virtual Method Slot: 65535
