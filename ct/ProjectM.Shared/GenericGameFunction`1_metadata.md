Type: ProjectM.Scripting.GenericGameFunction`1:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: EMPTY_ARRAY
		Type: ProjectM.Scripting.DelegateAndComponentType`1<T>[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _GameFunctions
		Type: System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Scripting.GameFunction`1<T>>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x040CAB30
		Ram Offset 0x1840cbd30
		Virtual Method Slot: 65535

	Method: CreateSortedFunctionsLists:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCDD00
		Ram Offset 0x184bcef00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: baseTypes
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: SetFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCE050
		Ram Offset 0x184bcf250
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
			Name: methodName
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: type
			Type: System.Type
			Default Value: 
	Method: TrySetFunction:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04BCE250
		Ram Offset 0x184bcf450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: methodInfo
			Type: System.Reflection.MethodInfo
			Default Value: 
		Parameter 1:
			Name: function
			Type: T
			Default Value: 
	Method: GetSortedFunctions:
		Accessibility: Public
		Return Type: ProjectM.Scripting.DelegateAndComponentType`1<T>[]
		File Offset 0x04BCDF20
		Ram Offset 0x184bcf120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: functionHash
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: gameObjectTypeId
			Type: System.Int32
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCDCD0
		Ram Offset 0x184bceed0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BCE920
		Ram Offset 0x184bcfb20
		Virtual Method Slot: 65535
