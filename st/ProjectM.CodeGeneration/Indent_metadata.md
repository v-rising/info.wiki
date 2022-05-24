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
		File Offset 0x0452EF00
		Ram Offset 0x18452fb00
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0108CB30
		Ram Offset 0x18108d730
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
		File Offset 0x02EBFB40
		Ram Offset 0x182ec0740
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
		File Offset 0x02EBFD90
		Ram Offset 0x182ec0990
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
		File Offset 0x0452EEA0
		Ram Offset 0x18452faa0
		Virtual Method Slot: 3

	Method: ApplyIndentOnRow:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0452EBF0
		Ram Offset 0x18452f7f0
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
		File Offset 0x0452EC60
		Ram Offset 0x18452f860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseText
			Type: System.String
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535
