Type: ProjectM.CodeGeneration.Indent:
	Base Class: 
		System.ValueType

	Interfaces:

	Static Field: None
		Type: ProjectM.CodeGeneration.Indent
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Tabs
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Spaces
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Method: get_TotalSpaces:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E72530
		Ram Offset 0x185e73730
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E18990
		Ram Offset 0x180e19b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tabs
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: spaces
			Type: System.Int32
			Default Value: 
	Method: op_Addition:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.Indent
		File Offset 0x0474C230
		Ram Offset 0x18474d430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.CodeGeneration.Indent
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.CodeGeneration.Indent
			Default Value: 
	Method: op_Subtraction:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.Indent
		File Offset 0x0474C460
		Ram Offset 0x18474d660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.CodeGeneration.Indent
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.CodeGeneration.Indent
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E724D0
		Ram Offset 0x185e736d0
		Virtual Method Slot: 3

	Method: ApplyIndentOnRow:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E72220
		Ram Offset 0x185e73420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: row
			Type: System.String
			Default Value: 
	Method: IndentText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E72290
		Ram Offset 0x185e73490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseText
			Type: System.String
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535
