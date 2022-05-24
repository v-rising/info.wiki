Type: ProjectM.CodeGeneration.CodeHelper:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: Endl
		Type: System.String
		Offset in Defining Type: 0x88BF3
		Has Default: False

	Method: AddEndlIfNotEmpty:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E6C0F0
		Ram Offset 0x185e6d2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: TryFindSection:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E6CE60
		Ram Offset 0x185e6e060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: headerTemplate
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: footerTemplate
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: id
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: originalText
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: contents
			Type: System.String
			Default Value: 
		Parameter 5:
			Name: indentedContents
			Type: System.String
			Default Value: 
		Parameter 6:
			Name: fullContents
			Type: System.String
			Default Value: 
		Parameter 7:
			Name: indent
			Type: ProjectM.CodeGeneration.Indent
			Default Value: 
	Method: Append:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E6C180
		Ram Offset 0x185e6d380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: row
			Type: ProjectM.CodeGeneration.ICodePart
			Default Value: 
	Method: ToLocalVariable:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E6CCD0
		Ram Offset 0x185e6ded0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: variableName
			Type: System.String
			Default Value: 
	Method: ToPrimitiveValue:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E6CD50
		Ram Offset 0x185e6df50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: GetNiceName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E6C390
		Ram Offset 0x185e6d590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeName
			Type: System.String
			Default Value: 
	Method: GetNiceName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E6C8B0
		Ram Offset 0x185e6dab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: GetSuffix:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E6CB30
		Ram Offset 0x185e6dd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeName
			Type: System.String
			Default Value: 
	Method: GetSuffix:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E6C930
		Ram Offset 0x185e6db30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E6D4F0
		Ram Offset 0x185e6e6f0
		Virtual Method Slot: 65535
