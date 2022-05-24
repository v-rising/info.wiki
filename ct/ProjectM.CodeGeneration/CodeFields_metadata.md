Type: ProjectM.CodeGeneration.CodeFields:
	Base Class: 
		System.Object

	Interfaces:
		ProjectM.CodeGeneration.ICodePart

	Static Field: Template
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Elements
		Type: System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeField>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Indent
		Type: ProjectM.CodeGeneration.Indent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RowBreaksBetweenElements
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MakeRegion
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Method: GetTemplate:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E6AEA0
		Ram Offset 0x185e6c0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E6B560
		Ram Offset 0x185e6c760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: indent
			Type: ProjectM.CodeGeneration.Indent
			Default Value: 
	Method: New:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeField
		File Offset 0x05E6AF30
		Ram Offset 0x185e6c130
		Virtual Method Slot: 65535

	Method: New:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeField
		File Offset 0x05E6B200
		Ram Offset 0x185e6c400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fieldType
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: fieldName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: defaultValue
			Type: System.String
			Default Value: 
	Method: New:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeField
		File Offset 0x05E6B1D0
		Ram Offset 0x185e6c3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fieldType
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: fieldName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: defaultValue
			Type: System.String
			Default Value: 
	Method: New:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeField
		File Offset 0x01665F20
		Ram Offset 0x181667120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fieldName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: defaultValue
			Type: System.String
			Default Value: 
	Method: New:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeField
		File Offset 0x05E6B140
		Ram Offset 0x185e6c340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accessor
			Type: ProjectM.CodeGeneration.Accessor
			Default Value: 
		Parameter 1:
			Name: fieldType
			Type: System.Type
			Default Value: 
		Parameter 2:
			Name: fieldName
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: System.String
			Default Value: 
	Method: New:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeField
		File Offset 0x01665E60
		Ram Offset 0x181667060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accessor
			Type: ProjectM.CodeGeneration.Accessor
			Default Value: 
		Parameter 1:
			Name: fieldName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: defaultValue
			Type: System.String
			Default Value: 
	Method: New:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeField
		File Offset 0x05E6B010
		Ram Offset 0x185e6c210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accessor
			Type: ProjectM.CodeGeneration.Accessor
			Default Value: 
		Parameter 1:
			Name: fieldType
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: fieldName
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: System.String
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E6B270
		Ram Offset 0x185e6c470
		Virtual Method Slot: 3

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E6B510
		Ram Offset 0x185e6c710
		Virtual Method Slot: 65535
