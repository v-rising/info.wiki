Type: Engine.Console.StunConsole:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: <ConsoleDataFolder>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: <Settings>k__BackingField
		Type: Engine.Console.PublicInterface.ConsoleSettingHandler
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: <Commands>k__BackingField
		Type: Engine.Console.PublicInterface.ConsoleCommandHandler
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: <UI>k__BackingField
		Type: Engine.Console.PublicInterface.ConsoleUIHandler
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: <ProfileData>k__BackingField
		Type: Engine.Console.PublicInterface.ConsoleProfileHandler
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_ConsoleDataFolder:
		Accessibility: Assembly
		Return Type: System.String
		File Offset 0x03DE8CB0
		Ram Offset 0x183de98b0
		Virtual Method Slot: 65535

	Method: set_ConsoleDataFolder:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03DE8EA0
		Ram Offset 0x183de9aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Settings:
		Accessibility: Public
		Return Type: Engine.Console.PublicInterface.ConsoleSettingHandler
		File Offset 0x03DE8D70
		Ram Offset 0x183de9970
		Virtual Method Slot: 65535

	Method: set_Settings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03DE8F80
		Ram Offset 0x183de9b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleSettingHandler
			Default Value: 
	Method: get_Commands:
		Accessibility: Public
		Return Type: Engine.Console.PublicInterface.ConsoleCommandHandler
		File Offset 0x03DE8C50
		Ram Offset 0x183de9850
		Virtual Method Slot: 65535

	Method: set_Commands:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03DE8E30
		Ram Offset 0x183de9a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleCommandHandler
			Default Value: 
	Method: get_UI:
		Accessibility: Public
		Return Type: Engine.Console.PublicInterface.ConsoleUIHandler
		File Offset 0x03DE8DD0
		Ram Offset 0x183de99d0
		Virtual Method Slot: 65535

	Method: set_UI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03DE8FF0
		Ram Offset 0x183de9bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleUIHandler
			Default Value: 
	Method: get_ProfileData:
		Accessibility: Public
		Return Type: Engine.Console.PublicInterface.ConsoleProfileHandler
		File Offset 0x03DE8D10
		Ram Offset 0x183de9910
		Virtual Method Slot: 65535

	Method: set_ProfileData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03DE8F10
		Ram Offset 0x183de9b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleProfileHandler
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03DE8C40
		Ram Offset 0x183de9840
		Virtual Method Slot: 65535

	Method: ResetConsole:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03DE88E0
		Ram Offset 0x183de94e0
		Virtual Method Slot: 65535

	Method: RegisterUI:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03DE8820
		Ram Offset 0x183de9420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: consoleUI
			Type: Engine.Console.IConsoleUI
			Default Value: 
	Method: Configure:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03DE8480
		Ram Offset 0x183de9080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: consoleDataStorageFolder
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: defaultProfileName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: profileUsage
			Type: Engine.Console.ConsoleProfileUsage
			Default Value: 
	Method: Configure:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03DE8590
		Ram Offset 0x183de9190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: consoleDataStorageFolder
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: defaultProfileName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: profileUsage
			Type: Engine.Console.ConsoleProfileUsage
			Default Value: 
		Parameter 3:
			Name: customSettingsManager
			Type: Engine.Console.Settings.ISettingManager
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03DE8B80
		Ram Offset 0x183de9780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 