Type: ProjectM.CodeGeneration.CodeHelper:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: Endl
		Type: System.String
		Offset in Defining Type: 0x7517A74
		Has Default: False

	Method: AddEndlIfNotEmpty:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04528AC0
		Ram Offset 0x1845296c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: TryFindSection:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04529830
		Ram Offset 0x18452a430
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
		File Offset 0x04528B50
		Ram Offset 0x184529750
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
		File Offset 0x045296A0
		Ram Offset 0x18452a2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: variableName
			Type: System.String
			Default Value: 
	Method: ToPrimitiveValue:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04529720
		Ram Offset 0x18452a320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: GetNiceName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04528D60
		Ram Offset 0x184529960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeName
			Type: System.String
			Default Value: 
	Method: GetNiceName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04529280
		Ram Offset 0x184529e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: GetSuffix:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04529500
		Ram Offset 0x18452a100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeName
			Type: System.String
			Default Value: 
	Method: GetSuffix:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04529300
		Ram Offset 0x184529f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04529EC0
		Ram Offset 0x18452aac0
		Virtual Method Slot: 65535
