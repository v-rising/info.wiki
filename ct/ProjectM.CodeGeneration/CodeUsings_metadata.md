Type: ProjectM.CodeGeneration.CodeUsings:
	Base Class: 
		System.Object

	Interfaces:
		ProjectM.CodeGeneration.ICodePart

	Field: _Inject
		Type: ProjectM.CodeGeneration.CodeInject
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _InjectSegment
		Type: ProjectM.CodeGeneration.CodeSegment
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _BaseUsings
		Type: System.Collections.Generic.HashSet`1<System.String>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _InjectedUsings
		Type: System.Collections.Generic.HashSet`1<System.String>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OldInjectedUsings
		Type: System.Collections.Generic.HashSet`1<System.String>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E713B0
		Ram Offset 0x185e725b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseUsings
			Type: ProjectM.CodeGeneration.CodeDetect
			Default Value: 
		Parameter 1:
			Name: additionalUsings
			Type: ProjectM.CodeGeneration.CodeInject
			Default Value: 
	Method: RegisterType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E71090
		Ram Offset 0x185e72290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: registerNestedTypesAsStaticAlias
			Type: System.Boolean
			Default Value: True
	Method: RegisterStaticUsing:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E70DB0
		Ram Offset 0x185e71fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: alias
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: fullTypeName
			Type: System.String
			Default Value: 
	Method: RegisterNamespace:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E70CF0
		Ram Offset 0x185e71ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: namespace
			Type: System.String
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E71270
		Ram Offset 0x185e72470
		Virtual Method Slot: 3
