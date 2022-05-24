Type: StunLocalization.Localization:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _LocalizedStrings
		Type: System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid,System.String>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _CurrentFilePath
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _CurrentLanguage
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: <IsAsianLanguage>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: <IsKorean>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Static Field: <IsChinese>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x1A
		Has Default: False

	Static Field: <IsJapanese>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x1B
		Has Default: False

	Static Field: OnLocalizationLoaded
		Type: System.Action
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: <Initialized>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Static Field: <Version>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Static Field: _Settings
		Type: StunLocalization.LocalizationSettings
		Offset in Defining Type: 0x30
		Has Default: False

	Method: get_CurrentLanguage:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00DB08E0
		Ram Offset 0x180db14e0
		Virtual Method Slot: 65535

	Method: set_CurrentLanguage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB0AE0
		Ram Offset 0x180db16e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IsAsianLanguage:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB09A0
		Ram Offset 0x180db15a0
		Virtual Method Slot: 65535

	Method: set_IsAsianLanguage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB0E10
		Ram Offset 0x180db1a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsKorean:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB0A60
		Ram Offset 0x180db1660
		Virtual Method Slot: 65535

	Method: set_IsKorean:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB0ED0
		Ram Offset 0x180db1ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsChinese:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB09E0
		Ram Offset 0x180db15e0
		Virtual Method Slot: 65535

	Method: set_IsChinese:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB0E50
		Ram Offset 0x180db1a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsJapanese:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB0A20
		Ram Offset 0x180db1620
		Virtual Method Slot: 65535

	Method: set_IsJapanese:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB0E90
		Ram Offset 0x180db1a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_Initialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB0960
		Ram Offset 0x180db1560
		Virtual Method Slot: 65535

	Method: set_Initialized:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB0DD0
		Ram Offset 0x180db19d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_Version:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DB0AA0
		Ram Offset 0x180db16a0
		Virtual Method Slot: 65535

	Method: set_Version:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB0F10
		Ram Offset 0x180db1b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_DefaultLanguage:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00DB0920
		Ram Offset 0x180db1520
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAFC70
		Ram Offset 0x180db0870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: StunLocalization.LocalizationSettings
			Default Value: 
	Method: LoadDefaultLanguage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAFD80
		Ram Offset 0x180db0980
		Virtual Method Slot: 65535

	Method: ClearLocalization:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAF500
		Ram Offset 0x180db0100
		Virtual Method Slot: 65535

	Method: LoadLanguage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAFEC0
		Ram Offset 0x180db0ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: language
			Type: System.String
			Default Value: 
	Method: LoadLanguages:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAFFA0
		Ram Offset 0x180db0ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: languages
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: SetLanguage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB0740
		Ram Offset 0x180db1340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: language
			Type: System.String
			Default Value: 
	Method: GetFilePath:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00DAF6A0
		Ram Offset 0x180db02a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: language
			Type: System.String
			Default Value: 
	Method: LoadLocalization:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB0110
		Ram Offset 0x180db0d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filePath
			Type: System.String
			Default Value: 
	Method: Log:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB06D0
		Ram Offset 0x180db12d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: log
			Type: System.String
			Default Value: 
	Method: LogError:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB05F0
		Ram Offset 0x180db11f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: error
			Type: System.String
			Default Value: 
	Method: LogWarning:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB0660
		Ram Offset 0x180db1260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: warning
			Type: System.String
			Default Value: 
	Method: GetKeys:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<ProjectM.AssetGuid>
		File Offset 0x00DAF8A0
		Ram Offset 0x180db04a0
		Virtual Method Slot: 65535

	Method: GetValues:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.String>
		File Offset 0x00DAF900
		Ram Offset 0x180db0500
		Virtual Method Slot: 65535

	Method: Get:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00DAF960
		Ram Offset 0x180db0560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: logIfNotExists
			Type: System.Boolean
			Default Value: True
	Method: Get:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00DAF980
		Ram Offset 0x180db0580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: ProjectM.AssetGuid
			Default Value: 
		Parameter 1:
			Name: logIfNotExists
			Type: System.Boolean
			Default Value: True
	Method: HasKey:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DAFBD0
		Ram Offset 0x180db07d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: ProjectM.AssetGuid
			Default Value: 