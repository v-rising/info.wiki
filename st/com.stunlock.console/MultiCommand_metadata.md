Type: Engine.Console.Commands.MultiCommand:
	Base Class: 
		Engine.Console.ConsoleCommand

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03DE58C0
		Ram Offset 0x183de64c0
		Virtual Method Slot: 65535

	Method: CustomArgumentSuggestionHandling:
		Accessibility: Private
		Return Type: Engine.Console.ISuggestionCollection
		File Offset 0x03DE53F0
		Ram Offset 0x183de5ff0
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
		File Offset 0x03DE5540
		Ram Offset 0x183de6140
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
		File Offset 0x03DE56C0
		Ram Offset 0x183de62c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: multiCommandString
			Type: System.String
			Default Value: 