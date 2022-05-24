Type: Engine.Console.Commands.KeybindingCreateBindingCommand:
	Base Class: 
		Engine.Console.ConsoleCommand

	Interfaces:

	Field: _TemporaryBindings
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056C94C0
		Ram Offset 0x1856ca6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: temporaryBindings
			Type: System.Boolean
			Default Value: 
	Method: CustomArgumentSuggestionHandling:
		Accessibility: Private
		Return Type: Engine.Console.ISuggestionCollection
		File Offset 0x056C8590
		Ram Offset 0x1856c9790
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
		File Offset 0x056C8620
		Ram Offset 0x1856c9820
		Virtual Method Slot: 9

		Parameter 0:
			Name: fullCommand
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: argumentString
			Type: System.String
			Default Value: 