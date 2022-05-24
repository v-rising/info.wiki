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
		File Offset 0x056CF3A0
		Ram Offset 0x1856d05a0
		Virtual Method Slot: 65535

	Method: set_ConsoleDataFolder:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x056CF590
		Ram Offset 0x1856d0790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Settings:
		Accessibility: Public
		Return Type: Engine.Console.PublicInterface.ConsoleSettingHandler
		File Offset 0x056CF460
		Ram Offset 0x1856d0660
		Virtual Method Slot: 65535

	Method: set_Settings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x056CF670
		Ram Offset 0x1856d0870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleSettingHandler
			Default Value: 
	Method: get_Commands:
		Accessibility: Public
		Return Type: Engine.Console.PublicInterface.ConsoleCommandHandler
		File Offset 0x056CF340
		Ram Offset 0x1856d0540
		Virtual Method Slot: 65535

	Method: set_Commands:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x056CF520
		Ram Offset 0x1856d0720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleCommandHandler
			Default Value: 
	Method: get_UI:
		Accessibility: Public
		Return Type: Engine.Console.PublicInterface.ConsoleUIHandler
		File Offset 0x056CF4C0
		Ram Offset 0x1856d06c0
		Virtual Method Slot: 65535

	Method: set_UI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x056CF6E0
		Ram Offset 0x1856d08e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleUIHandler
			Default Value: 
	Method: get_ProfileData:
		Accessibility: Public
		Return Type: Engine.Console.PublicInterface.ConsoleProfileHandler
		File Offset 0x056CF400
		Ram Offset 0x1856d0600
		Virtual Method Slot: 65535

	Method: set_ProfileData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x056CF600
		Ram Offset 0x1856d0800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleProfileHandler
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x056CF330
		Ram Offset 0x1856d0530
		Virtual Method Slot: 65535

	Method: ResetConsole:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056CEFD0
		Ram Offset 0x1856d01d0
		Virtual Method Slot: 65535

	Method: RegisterUI:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056CEF10
		Ram Offset 0x1856d0110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: consoleUI
			Type: Engine.Console.IConsoleUI
			Default Value: 
	Method: Configure:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056CEB70
		Ram Offset 0x1856cfd70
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
		File Offset 0x056CEC80
		Ram Offset 0x1856cfe80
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
		File Offset 0x056CF270
		Ram Offset 0x1856d0470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 