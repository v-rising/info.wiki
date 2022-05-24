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
		File Offset 0x03DE2DD0
		Ram Offset 0x183de39d0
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
		File Offset 0x03DE1EA0
		Ram Offset 0x183de2aa0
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
		File Offset 0x03DE1F30
		Ram Offset 0x183de2b30
		Virtual Method Slot: 9

		Parameter 0:
			Name: fullCommand
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: argumentString
			Type: System.String
			Default Value: 