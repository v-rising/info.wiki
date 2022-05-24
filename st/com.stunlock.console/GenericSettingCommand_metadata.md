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
		File Offset 0x03DE1700
		Ram Offset 0x183de2300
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
		File Offset 0x03DE1240
		Ram Offset 0x183de1e40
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
		File Offset 0x03DE1380
		Ram Offset 0x183de1f80
		Virtual Method Slot: 9

		Parameter 0:
			Name: fullCommand
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: argumentString
			Type: System.String
			Default Value: 