Type: Engine.Console.Settings.ConsoleSetting:
	Base Class: 
		System.Object

	Interfaces:

	Field: _StorageType
		Type: Engine.Console.Settings.SettingStorageType
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _RealStorageType
		Type: System.Type
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SettingName
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _SettingDescription
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _StoreOnDisk
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _DefaultValue
		Type: System.Object
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _NonStoredValue
		Type: System.Object
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _SettingChangedDelegate
		Type: System.Action`1<Engine.Console.Settings.ConsoleSetting>
		Offset in Defining Type: 0x48
		Has Default: False

	Method: get_StorageType:
		Accessibility: Public
		Return Type: Engine.Console.Settings.SettingStorageType
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: get_SettingName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: get_SettingDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02877C60
		Ram Offset 0x182878860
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
			Name: storageType
			Type: Engine.Console.Settings.SettingStorageType
			Default Value: 
		Parameter 4:
			Name: defaultValue
			Type: System.Object
			Default Value: 
		Parameter 5:
			Name: settingChangedDelegate
			Type: System.Action`1<Engine.Console.Settings.ConsoleSetting>
			Default Value: 
	Method: GetSettingValueText:
		Accessibility: Assembly
		Return Type: System.String
		File Offset 0x02876E70
		Ram Offset 0x182877a70
		Virtual Method Slot: 65535

	Method: SetValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028776E0
		Ram Offset 0x1828782e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: SetValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02877670
		Ram Offset 0x182878270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: SetValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02877750
		Ram Offset 0x182878350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: SetValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028777C0
		Ram Offset 0x1828783c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 
	Method: SetValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02877630
		Ram Offset 0x182878230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: AssertValueType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02876B40
		Ram Offset 0x182877740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: expectedStorageType
			Type: Engine.Console.Settings.SettingStorageType
			Default Value: 
	Method: SetVerifiedValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02877830
		Ram Offset 0x182878430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: GetValue:
		Accessibility: Public
		Return Type: T
		File Offset 0x00F43510
		Ram Offset 0x180f44110
		Virtual Method Slot: 65535

	Method: GetValue:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x02876ED0
		Ram Offset 0x182877ad0
		Virtual Method Slot: 65535

	Method: TryParseAndSetSetting:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02877930
		Ram Offset 0x182878530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unparsedValue
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: parsedValue
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: errorMessage
			Type: System.String
			Default Value: 
	Method: InvokeSettingChanged:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028775E0
		Ram Offset 0x1828781e0
		Virtual Method Slot: 65535
