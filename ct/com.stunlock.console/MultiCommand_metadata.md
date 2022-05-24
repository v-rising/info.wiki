Type: Engine.Console.Commands.MultiCommand:
	Base Class: 
		Engine.Console.ConsoleCommand

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056CBFB0
		Ram Offset 0x1856cd1b0
		Virtual Method Slot: 65535

	Method: CustomArgumentSuggestionHandling:
		Accessibility: Private
		Return Type: Engine.Console.ISuggestionCollection
		File Offset 0x056CBAE0
		Ram Offset 0x1856ccce0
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
		File Offset 0x056CBC30
		Ram Offset 0x1856cce30
		Virtual Method Slot: 9

		Parameter 0:
			Name: fullCommand
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: argumentString
			Type: System.String
			Default Value: 
	Method: SplitCommands:
		Accessibility: Private
		Return Type: System.String[]
		File Offset 0x056CBDB0
		Ram Offset 0x1856ccfb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: multiCommandString
			Type: System.String
			Default Value: 