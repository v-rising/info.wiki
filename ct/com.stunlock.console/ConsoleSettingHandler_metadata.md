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
		File Offset 0x040B3470
		Ram Offset 0x1840b4670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleSettingHandler/SettingChangedDelegate
			Default Value: 
	Method: remove_SettingChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B3560
		Ram Offset 0x1840b4760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleSettingHandler/SettingChangedDelegate
			Default Value: 
	Method: get_Settings:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<Engine.Console.Settings.ConsoleSetting>
		File Offset 0x040B3510
		Ram Offset 0x1840b4710
		Virtual Method Slot: 65535

	Method: get_HasSettingManager:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x010A3FC0
		Ram Offset 0x1810a51c0
		Virtual Method Slot: 65535

	Method: get_SettingManager:
		Accessibility: Public
		Return Type: Engine.Console.Settings.ISettingManager
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: SettingValueChanged:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x040B32F0
		Ram Offset 0x1840b44f0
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
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingCommandPrefix
			Type: System.String
			Default Value: 
	Method: InitializeCopyCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B22D0
		Ram Offset 0x1840b34d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: copyToClipboardDelegate
			Type: System.Action`1<System.String>
			Default Value: 
	Method: SetSettingManager:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B2F20
		Ram Offset 0x1840b4120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: customManager
			Type: Engine.Console.Settings.ISettingManager
			Default Value: 
	Method: RegisterStringSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B2E70
		Ram Offset 0x1840b4070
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
		File Offset 0x040B2A50
		Ram Offset 0x1840b3c50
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
		File Offset 0x040B2CF0
		Ram Offset 0x1840b3ef0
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
		File Offset 0x040B27A0
		Ram Offset 0x1840b39a0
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
		File Offset 0x040B2880
		Ram Offset 0x1840b3a80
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
		File Offset 0x040B2DC0
		Ram Offset 0x1840b3fc0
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
		File Offset 0x040B2B30
		Ram Offset 0x1840b3d30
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
		File Offset 0x040B2C10
		Ram Offset 0x1840b3e10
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
		File Offset 0x040B26B0
		Ram Offset 0x1840b38b0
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
		File Offset 0x040B2960
		Ram Offset 0x1840b3b60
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
		File Offset 0x040B2500
		Ram Offset 0x1840b3700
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
		File Offset 0x040B3310
		Ram Offset 0x1840b4510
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
		File Offset 0x040B2250
		Ram Offset 0x1840b3450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settingName
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B3390
		Ram Offset 0x1840b4590
		Virtual Method Slot: 65535
