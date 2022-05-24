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
		File Offset 0x05E6EFD0
		Ram Offset 0x185e701d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: templatePath
			Type: System.String
			Default Value: 
	Method: FromText:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplateSource
		File Offset 0x05E6F0C0
		Ram Offset 0x185e702c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseText
			Type: System.String
			Default Value: 
	Method: TryFindSubTemplate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x05E6F3C0
		Ram Offset 0x185e705c0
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
		File Offset 0x00CA6D70
		Ram Offset 0x180ca7f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseText
			Type: System.String
			Default Value: 
	Method: Instansiate:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplate
		File Offset 0x05E6F3B0
		Ram Offset 0x185e705b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: templateData
			Type: ProjectM.CodeGeneration.CodeTemplateData
			Default Value: 
	Method: Instansiate:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeTemplate
		File Offset 0x05E6F120
		Ram Offset 0x185e70320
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
		File Offset 0x05E6F500
		Ram Offset 0x185e70700
		Virtual Method Slot: 65535
