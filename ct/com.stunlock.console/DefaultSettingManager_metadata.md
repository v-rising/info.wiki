Type: Engine.Console.Settings.DefaultSettingManager:
	Base Class: 
		System.Object

	Interfaces:
		Engine.Console.Settings.ISettingManager

	Static Field: SettingsFileName
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ConsoleSettings.cfg

	Field: _Settings
		Type: System.Collections.Generic.Dictionary`2<System.String,System.String>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Loaded
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056C78B0
		Ram Offset 0x1856c8ab0
		Virtual Method Slot: 65535

	Method: LoadSettings:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x056C7050
		Ram Offset 0x1856c8250
		Virtual Method Slot: 4

	Method: SaveSettings:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x056C7310
		Ram Offset 0x1856c8510
		Virtual Method Slot: 5

	Method: SetBooleanSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056C75F0
		Ram Offset 0x1856c87f0
		Virtual Method Slot: 6

		Parameter 0:
			Name: optionName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: SetFloatSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056C7700
		Ram Offset 0x1856c8900
		Virtual Method Slot: 7

		Parameter 0:
			Name: optionName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
	Method: SetIntegerSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056C7790
		Ram Offset 0x1856c8990
		Virtual Method Slot: 8

		Parameter 0:
			Name: optionName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: SetDoubleSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056C7670
		Ram Offset 0x1856c8870
		Virtual Method Slot: 9

		Parameter 0:
			Name: optionName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Double
			Default Value: 
	Method: SetStringSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056C7810
		Ram Offset 0x1856c8a10
		Virtual Method Slot: 10

		Parameter 0:
			Name: optionName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.String
			Default Value: 
	Method: GetBooleanSetting:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x056C6E70
		Ram Offset 0x1856c8070
		Virtual Method Slot: 11

		Parameter 0:
			Name: optionName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: defaultValue
			Type: System.Boolean
			Default Value: 
	Method: GetFloatSetting:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x056C6F30
		Ram Offset 0x1856c8130
		Virtual Method Slot: 12

		Parameter 0:
			Name: optionName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: defaultValue
			Type: System.Single
			Default Value: 
	Method: GetIntegerSetting:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x056C6F90
		Ram Offset 0x1856c8190
		Virtual Method Slot: 13

		Parameter 0:
			Name: optionName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: defaultValue
			Type: System.Int32
			Default Value: 
	Method: GetDoubleSetting:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x056C6ED0
		Ram Offset 0x1856c80d0
		Virtual Method Slot: 14

		Parameter 0:
			Name: optionName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: defaultValue
			Type: System.Double
			Default Value: 
	Method: GetStringSetting:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x056C6FF0
		Ram Offset 0x1856c81f0
		Virtual Method Slot: 15

		Parameter 0:
			Name: optionName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: defaultValue
			Type: System.String
			Default Value: 
	Method: GetSetting:
		Accessibility: Private
		Return Type: SettingType
		File Offset 0x026C43C0
		Ram Offset 0x1826c55c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: optionName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: defaultValue
			Type: SettingType
			Default Value: 