Type: ProjectM.CodeGeneration.CodeField:
	Base Class: 
		System.Object

	Interfaces:
		ProjectM.CodeGeneration.ICodePart

	Field: Accessors
		Type: ProjectM.CodeGeneration.Accessor
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Type
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Name
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: DefaultValue
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: AttributesOnSameRow
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Attributes
		Type: System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeAttribute>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E6ABE0
		Ram Offset 0x185e6bde0
		Virtual Method Slot: 3

	Method: AddAttribute:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeAttribute
		File Offset 0x01665CE0
		Ram Offset 0x181666ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parameters
			Type: System.String[]
			Default Value: 
	Method: AddAttribute:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeAttribute
		File Offset 0x01665DB0
		Ram Offset 0x181666fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parameters
			Type: System.String
			Default Value: 
	Method: AddAttribute:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeAttribute
		File Offset 0x05E6AB50
		Ram Offset 0x185e6bd50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attributeType
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: parameters
			Type: System.String[]
			Default Value: 
	Method: AddAttribute:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeAttribute
		File Offset 0x05E6AB00
		Ram Offset 0x185e6bd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attributeType
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: parameters
			Type: System.String
			Default Value: 
	Method: AddAttribute:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeAttribute
		File Offset 0x05E6AA90
		Ram Offset 0x185e6bc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attributeType
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: parameters
			Type: System.String[]
			Default Value: 
	Method: AddAttribute:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeAttribute
		File Offset 0x05E6A9D0
		Ram Offset 0x185e6bbd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attributeType
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: parameters
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E6AE20
		Ram Offset 0x185e6c020
		Virtual Method Slot: 65535
