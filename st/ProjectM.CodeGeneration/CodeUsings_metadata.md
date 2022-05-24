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
		File Offset 0x0452DD80
		Ram Offset 0x18452e980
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
		File Offset 0x0452DA60
		Ram Offset 0x18452e660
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
		File Offset 0x0452D780
		Ram Offset 0x18452e380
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
		File Offset 0x0452D6C0
		Ram Offset 0x18452e2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: namespace
			Type: System.String
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0452DC40
		Ram Offset 0x18452e840
		Virtual Method Slot: 3
