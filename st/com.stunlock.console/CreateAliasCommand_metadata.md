Type: Engine.Console.Commands.CreateAliasCommand:
	Base Class: 
		Engine.Console.ConsoleCommand

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0287FDB0
		Ram Offset 0x1828809b0
		Virtual Method Slot: 65535

	Method: CustomArgumentSuggestionHandling:
		Accessibility: Public
		Return Type: Engine.Console.ISuggestionCollection
		File Offset 0x0287F7F0
		Ram Offset 0x1828803f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: Engine.Console.ConsoleCommand/UserTextInput
			Default Value: 
		Parameter 1:
			Name: customArgumentDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: argumentSuggestionOffset
			Type: System.Int32
			Default Value: 
	Method: ExecuteCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0287F930
		Ram Offset 0x182880530
		Virtual Method Slot: 9

		Parameter 0:
			Name: fullCommand
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: argumentString
			Type: System.String
			Default Value: 