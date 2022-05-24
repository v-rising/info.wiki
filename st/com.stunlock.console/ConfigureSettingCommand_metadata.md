Type: Engine.Console.Settings.ConfigureSettingCommand:
	Base Class: 
		Engine.Console.ConsoleCommand

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02865140
		Ram Offset 0x182865d40
		Virtual Method Slot: 65535

	Method: CustomArgumentSuggestionHandling:
		Accessibility: Private
		Return Type: Engine.Console.ISuggestionCollection
		File Offset 0x028642F0
		Ram Offset 0x182864ef0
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
		File Offset 0x02864CA0
		Ram Offset 0x1828658a0
		Virtual Method Slot: 9

		Parameter 0:
			Name: fullCommand
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: argumentString
			Type: System.String
			Default Value: 