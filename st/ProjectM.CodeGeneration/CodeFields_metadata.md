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
		File Offset 0x04527870
		Ram Offset 0x184528470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04527F30
		Ram Offset 0x184528b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: indent
			Type: ProjectM.CodeGeneration.Indent
			Default Value: 
	Method: New:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeField
		File Offset 0x04527900
		Ram Offset 0x184528500
		Virtual Method Slot: 65535

	Method: New:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeField
		File Offset 0x04527BD0
		Ram Offset 0x1845287d0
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
		File Offset 0x04527BA0
		Ram Offset 0x1845287a0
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
		File Offset 0x0035ED40
		Ram Offset 0x18035f940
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
		File Offset 0x04527B10
		Ram Offset 0x184528710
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
		File Offset 0x0035EC80
		Ram Offset 0x18035f880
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
		File Offset 0x045279E0
		Ram Offset 0x1845285e0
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
		File Offset 0x04527C40
		Ram Offset 0x184528840
		Virtual Method Slot: 3

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04527EE0
		Ram Offset 0x184528ae0
		Virtual Method Slot: 65535
