Type: Engine.Console.DefaultConsoleCommand:
	Base Class: 
		Engine.Console.ConsoleCommand

	Interfaces:

	Field: _ProperDelegate
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _CommandDelegate
		Type: System.Delegate
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _DelegateArgumentTypes
		Type: System.Collections.Generic.List`1<System.Type>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _DelegateArgumentTypeNames
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _OptionalArguments
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Object>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _RequiredArgumentCount
		Type: System.Int32
		Offset in Defining Type: 0x68
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040BDF10
		Ram Offset 0x1840bf110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: commandDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: commandDelegate
			Type: System.Delegate
			Default Value: 
	Method: InitializeDelegate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040BD8F0
		Ram Offset 0x1840beaf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: System.String
			Default Value: 
	Method: SetArgumentInfo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026C1B70
		Ram Offset 0x1826c2d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: argumentID
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: argumentName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: argumentDescription
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: T
			Default Value: 
		Parameter 4:
			Name: autoAdjustArgumentCase
			Type: System.Boolean
			Default Value: True
		Parameter 5:
			Name: suggestionFiltering
			Type: Engine.Console.SuggestionFilter
			Default Value: 1
		Parameter 6:
			Name: suggestionSorting
			Type: Engine.Console.SuggestionSorter
			Default Value: 0
	Method: UpdateRequiredArgumentCount:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040BDE90
		Ram Offset 0x1840bf090
		Virtual Method Slot: 65535

	Method: TryGetDefaultValue:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x040BDDF0
		Ram Offset 0x1840beff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: argIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: defaultValue
			Type: System.Object
			Default Value: 
	Method: IsParseableType:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x040BDD90
		Ram Offset 0x1840bef90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: ExecuteCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040BCE30
		Ram Offset 0x1840be030
		Virtual Method Slot: 9

		Parameter 0:
			Name: fullCommand
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: argumentString
			Type: System.String
			Default Value: 