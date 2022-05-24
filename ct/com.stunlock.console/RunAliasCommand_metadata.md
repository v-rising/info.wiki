Type: Engine.Console.Commands.RunAliasCommand:
	Base Class: 
		Engine.Console.ConsoleCommand

	Interfaces:

	Field: _Alias
		Type: Engine.Console.ConsoleAlias
		Offset in Defining Type: 0x40
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056CCE60
		Ram Offset 0x1856ce060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: alias
			Type: Engine.Console.ConsoleAlias
			Default Value: 
	Method: GetArgumentSuggestions:
		Accessibility: Public
		Return Type: Engine.Console.ISuggestionCollection
		File Offset 0x056CCB80
		Ram Offset 0x1856cdd80
		Virtual Method Slot: 8

		Parameter 0:
			Name: fullArgumentString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: customDefaultDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: activeArgument
			Type: Engine.Console.ConsoleCommand/Argument
			Default Value: 
		Parameter 3:
			Name: argumentSuggestionOffset
			Type: System.Int32
			Default Value: 
	Method: ExecuteCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056CC9A0
		Ram Offset 0x1856cdba0
		Virtual Method Slot: 9

		Parameter 0:
			Name: fullCommand
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: argumentString
			Type: System.String
			Default Value: 