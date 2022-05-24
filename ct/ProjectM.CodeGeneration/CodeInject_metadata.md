Type: ProjectM.CodeGeneration.CodeInject:
	Base Class: 
		ProjectM.CodeGeneration.CodeSegment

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
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OriginalContents
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OriginalIndentedContents
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: OriginalFullContents
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: KeepHeaderAndFooter
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E6DC10
		Ram Offset 0x185e6ee10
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
		Return Type: ProjectM.CodeGeneration.CodeInject
		File Offset 0x05E6D540
		Ram Offset 0x185e6e740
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
		File Offset 0x05E6D6D0
		Ram Offset 0x185e6e8d0
		Virtual Method Slot: 3

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E6DB90
		Ram Offset 0x185e6ed90
		Virtual Method Slot: 65535
