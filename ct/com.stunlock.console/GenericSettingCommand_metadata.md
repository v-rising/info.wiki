Type: Engine.Console.Settings.GenericSettingCommand:
	Base Class: 
		Engine.Console.ConsoleCommand

	Interfaces:

	Field: _Setting
		Type: Engine.Console.Settings.ConsoleSetting
		Offset in Defining Type: 0x40
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056C7DF0
		Ram Offset 0x1856c8ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingCommandPrefix
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: setting
			Type: Engine.Console.Settings.ConsoleSetting
			Default Value: 
	Method: CustomArgumentSuggestionHandling:
		Accessibility: Private
		Return Type: Engine.Console.ISuggestionCollection
		File Offset 0x056C7930
		Ram Offset 0x1856c8b30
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
		File Offset 0x056C7A70
		Ram Offset 0x1856c8c70
		Virtual Method Slot: 9

		Parameter 0:
			Name: fullCommand
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: argumentString
			Type: System.String
			Default Value: 