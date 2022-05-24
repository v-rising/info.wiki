Type: ProjectM.CodeGeneration.CodeDetect:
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

	Field: ID
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Contents
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: IndentedContents
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FullContents
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Indent
		Type: ProjectM.CodeGeneration.Indent
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04527310
		Ram Offset 0x184527f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: currentContents
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: indentedContents
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: currentFullContents
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: indent
			Type: ProjectM.CodeGeneration.Indent
			Default Value: 
	Method: Find:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeDetect
		File Offset 0x04527100
		Ram Offset 0x184527d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.String
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 3

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04527290
		Ram Offset 0x184527e90
		Virtual Method Slot: 65535
