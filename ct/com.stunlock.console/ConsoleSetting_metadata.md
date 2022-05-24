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
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: get_SettingName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: get_SettingDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B4720
		Ram Offset 0x1840b5920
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
		File Offset 0x040B3930
		Ram Offset 0x1840b4b30
		Virtual Method Slot: 65535

	Method: SetValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B41A0
		Ram Offset 0x1840b53a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: SetValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B4130
		Ram Offset 0x1840b5330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: SetValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B4210
		Ram Offset 0x1840b5410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: SetValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B4280
		Ram Offset 0x1840b5480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 
	Method: SetValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B40F0
		Ram Offset 0x1840b52f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: AssertValueType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040B3600
		Ram Offset 0x1840b4800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: expectedStorageType
			Type: Engine.Console.Settings.SettingStorageType
			Default Value: 
	Method: SetVerifiedValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040B42F0
		Ram Offset 0x1840b54f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: GetValue:
		Accessibility: Public
		Return Type: T
		File Offset 0x026B7880
		Ram Offset 0x1826b8a80
		Virtual Method Slot: 65535

	Method: GetValue:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x040B3990
		Ram Offset 0x1840b4b90
		Virtual Method Slot: 65535

	Method: TryParseAndSetSetting:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x040B43F0
		Ram Offset 0x1840b55f0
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
		File Offset 0x040B40A0
		Ram Offset 0x1840b52a0
		Virtual Method Slot: 65535
