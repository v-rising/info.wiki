Type: Engine.Console.PublicInterface.ConsoleSettingHandler:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Engine.Console.PublicInterface.ConsoleSettingHandler/SettingChangedDelegate

	Field: _SettingCommandPrefix
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _SettingManager
		Type: Engine.Console.Settings.ISettingManager
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ToggleSettingCommand
		Type: Engine.Console.Settings.ToggleSettingCommand
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _SettingCommands
		Type: System.Collections.Generic.Dictionary`2<System.String,Engine.Console.Settings.GenericSettingCommand>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Settings
		Type: System.Collections.Generic.Dictionary`2<System.String,Engine.Console.Settings.ConsoleSetting>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SettingChanged
		Type: Engine.Console.PublicInterface.ConsoleSettingHandler/SettingChangedDelegate
		Offset in Defining Type: 0x38
		Has Default: False

	Method: add_SettingChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028769B0
		Ram Offset 0x1828775b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleSettingHandler/SettingChangedDelegate
			Default Value: 
	Method: remove_SettingChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02876AA0
		Ram Offset 0x1828776a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleSettingHandler/SettingChangedDelegate
			Default Value: 
	Method: get_Settings:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<Engine.Console.Settings.ConsoleSetting>
		File Offset 0x02876A50
		Ram Offset 0x182877650
		Virtual Method Slot: 65535

	Method: get_HasSettingManager:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0188DEC0
		Ram Offset 0x18188eac0
		Virtual Method Slot: 65535

	Method: get_SettingManager:
		Accessibility: Public
		Return Type: Engine.Console.Settings.ISettingManager
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: SettingValueChanged:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02876830
		Ram Offset 0x182877430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: setting
			Type: Engine.Console.Settings.ConsoleSetting
			Default Value: 
		Parameter 1:
			Name: parsedValue
			Type: System.Object
			Default Value: 
	Method: SetSettingCommandPrefix:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingCommandPrefix
			Type: System.String
			Default Value: 
	Method: InitializeCopyCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02875810
		Ram Offset 0x182876410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: copyToClipboardDelegate
			Type: System.Action`1<System.String>
			Default Value: 
	Method: SetSettingManager:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02876460
		Ram Offset 0x182877060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: customManager
			Type: Engine.Console.Settings.ISettingManager
			Default Value: 
	Method: RegisterStringSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028763B0
		Ram Offset 0x182876fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: settingDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: storeOnDisk
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: System.String
			Default Value: 
	Method: RegisterFloatSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02875F90
		Ram Offset 0x182876b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: settingDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: storeOnDisk
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: System.Single
			Default Value: 
	Method: RegisterIntegerSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02876230
		Ram Offset 0x182876e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: settingDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: storeOnDisk
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: System.Int32
			Default Value: 
	Method: RegisterBooleanSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02875CE0
		Ram Offset 0x1828768e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: settingDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: storeOnDisk
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: System.Boolean
			Default Value: 
	Method: RegisterDoubleSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02875DC0
		Ram Offset 0x1828769c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: settingDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: storeOnDisk
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: System.Double
			Default Value: 
	Method: RegisterStringSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02876300
		Ram Offset 0x182876f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: settingDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: storeOnDisk
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: settingChanged
			Type: System.Action`1<Engine.Console.Settings.ConsoleSetting>
			Default Value: 
	Method: RegisterFloatSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02876070
		Ram Offset 0x182876c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: settingDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: storeOnDisk
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: settingChanged
			Type: System.Action`1<Engine.Console.Settings.ConsoleSetting>
			Default Value: 
	Method: RegisterIntegerSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02876150
		Ram Offset 0x182876d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: settingDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: storeOnDisk
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: settingChanged
			Type: System.Action`1<Engine.Console.Settings.ConsoleSetting>
			Default Value: 
	Method: RegisterBooleanSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02875BF0
		Ram Offset 0x1828767f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: settingDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: storeOnDisk
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: settingChanged
			Type: System.Action`1<Engine.Console.Settings.ConsoleSetting>
			Default Value: 
	Method: RegisterDoubleSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02875EA0
		Ram Offset 0x182876aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: settingDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: storeOnDisk
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: System.Double
			Default Value: 
		Parameter 4:
			Name: settingChanged
			Type: System.Action`1<Engine.Console.Settings.ConsoleSetting>
			Default Value: 
	Method: NewSetting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02875A40
		Ram Offset 0x182876640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: setting
			Type: Engine.Console.Settings.ConsoleSetting
			Default Value: 
	Method: TryGetSetting:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02876850
		Ram Offset 0x182877450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: setting
			Type: Engine.Console.Settings.ConsoleSetting
			Default Value: 
	Method: GetSetting:
		Accessibility: Public
		Return Type: Engine.Console.Settings.ConsoleSetting
		File Offset 0x02875790
		Ram Offset 0x182876390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingName
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028768D0
		Ram Offset 0x1828774d0
		Virtual Method Slot: 65535
