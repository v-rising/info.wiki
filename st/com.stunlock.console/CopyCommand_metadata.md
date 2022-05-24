Type: Engine.Console.Commands.CopyCommand:
	Base Class: 
		Engine.Console.ConsoleCommand

	Interfaces:

	Nested Types:
		Engine.Console.Commands.CopyCommand/<>c__DisplayClass3_0

	Field: _CopyToClipboard
		Type: System.Action`1<System.String>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0287F6A0
		Ram Offset 0x1828802a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: copyToClipboard
			Type: System.Action`1<System.String>
			Default Value: 
	Method: CustomArgumentSuggestionHandling:
		Accessibility: Public
		Return Type: Engine.Console.ISuggestionCollection
		File Offset 0x0287F240
		Ram Offset 0x18287fe40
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
		File Offset 0x0287F280
		Ram Offset 0x18287fe80
		Virtual Method Slot: 9

		Parameter 0:
			Name: fullCommand
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: argumentString
			Type: System.String
			Default Value: 