Type: ProjectM.Scripting.GameFunction`1:
	Base Class: 
		System.Object

	Interfaces:
		ProjectM.Scripting.IGameFunction

	Static Field: EMPTY_ARRAY
		Type: ProjectM.Scripting.DelegateAndComponentType`1<T>[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _FunctionDict
		Type: System.Collections.Generic.Dictionary`2<System.String,T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _SortedFunctions
		Type: System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Scripting.DelegateAndComponentType`1<T>[]>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _LoadList
		Type: System.Collections.Generic.List`1<ProjectM.Scripting.DelegateAndComponentType`1<T>>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x042E4040
		Ram Offset 0x1842e5240
		Virtual Method Slot: 65535

	Method: CreateSortedFunctionsLists:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x042E2BE0
		Ram Offset 0x1842e3de0
		Virtual Method Slot: 4

		Parameter 0:
			Name: typeId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: baseTypes
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: HasFunctions:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x042E3000
		Ram Offset 0x1842e4200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObjectTypeId
			Type: System.Int32
			Default Value: 
	Method: GetSortedFunctions:
		Accessibility: Public
		Return Type: ProjectM.Scripting.DelegateAndComponentType`1<T>[]
		File Offset 0x042E2EF0
		Ram Offset 0x1842e40f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObjectTypeId
			Type: System.Int32
			Default Value: 
	Method: SetFunction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x042E3540
		Ram Offset 0x1842e4740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: method
			Type: System.Reflection.MethodInfo
			Default Value: 
		Parameter 2:
			Name: type
			Type: System.Type
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x042E2B60
		Ram Offset 0x1842e3d60
		Virtual Method Slot: 65535

	Method: TrySetFunction:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x042E3650
		Ram Offset 0x1842e4850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: methodInfo
			Type: System.Reflection.MethodInfo
			Default Value: 
		Parameter 1:
			Name: function
			Type: T
			Default Value: 
	Method: IsMethodCompatibleWithDelegate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x042E3060
		Ram Offset 0x1842e4260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: method
			Type: System.Reflection.MethodInfo
			Default Value: 
	Method: ParametersEqual:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x042E3300
		Ram Offset 0x1842e4500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: System.Reflection.ParameterInfo[]
			Default Value: 
		Parameter 1:
			Name: b
			Type: System.Reflection.ParameterInfo[]
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x042E3F90
		Ram Offset 0x1842e5190
		Virtual Method Slot: 65535
