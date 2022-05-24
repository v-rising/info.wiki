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
		File Offset 0x045275B0
		Ram Offset 0x1845281b0
		Virtual Method Slot: 3

	Method: AddAttribute:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeAttribute
		File Offset 0x0035EB00
		Ram Offset 0x18035f700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parameters
			Type: System.String[]
			Default Value: 
	Method: AddAttribute:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeAttribute
		File Offset 0x0035EBD0
		Ram Offset 0x18035f7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parameters
			Type: System.String
			Default Value: 
	Method: AddAttribute:
		Accessibility: Public
		Return Type: ProjectM.CodeGeneration.CodeAttribute
		File Offset 0x04527520
		Ram Offset 0x184528120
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
		File Offset 0x045274D0
		Ram Offset 0x1845280d0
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
		File Offset 0x04527460
		Ram Offset 0x184528060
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
		File Offset 0x045273A0
		Ram Offset 0x184527fa0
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
		File Offset 0x045277F0
		Ram Offset 0x1845283f0
		Virtual Method Slot: 65535
