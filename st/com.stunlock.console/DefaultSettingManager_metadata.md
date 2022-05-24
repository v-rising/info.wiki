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
		File Offset 0x03DE11C0
		Ram Offset 0x183de1dc0
		Virtual Method Slot: 65535

	Method: LoadSettings:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03DE0960
		Ram Offset 0x183de1560
		Virtual Method Slot: 4

	Method: SaveSettings:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03DE0C20
		Ram Offset 0x183de1820
		Virtual Method Slot: 5

	Method: SetBooleanSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03DE0F00
		Ram Offset 0x183de1b00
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
		File Offset 0x03DE1010
		Ram Offset 0x183de1c10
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
		File Offset 0x03DE10A0
		Ram Offset 0x183de1ca0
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
		File Offset 0x03DE0F80
		Ram Offset 0x183de1b80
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
		File Offset 0x03DE1120
		Ram Offset 0x183de1d20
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
		File Offset 0x03DE0780
		Ram Offset 0x183de1380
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
		File Offset 0x03DE0840
		Ram Offset 0x183de1440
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
		File Offset 0x03DE08A0
		Ram Offset 0x183de14a0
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
		File Offset 0x03DE07E0
		Ram Offset 0x183de13e0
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
		File Offset 0x03DE0900
		Ram Offset 0x183de1500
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
		File Offset 0x00F50050
		Ram Offset 0x180f50c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: optionName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: defaultValue
			Type: SettingType
			Default Value: 