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
		File Offset 0x0258A300
		Ram Offset 0x18258b500
		Virtual Method Slot: 65535

	Method: set_CurrentLanguage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0258A500
		Ram Offset 0x18258b700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IsAsianLanguage:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258A3C0
		Ram Offset 0x18258b5c0
		Virtual Method Slot: 65535

	Method: set_IsAsianLanguage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0258A830
		Ram Offset 0x18258ba30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsKorean:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258A480
		Ram Offset 0x18258b680
		Virtual Method Slot: 65535

	Method: set_IsKorean:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0258A8F0
		Ram Offset 0x18258baf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsChinese:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258A400
		Ram Offset 0x18258b600
		Virtual Method Slot: 65535

	Method: set_IsChinese:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0258A870
		Ram Offset 0x18258ba70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsJapanese:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258A440
		Ram Offset 0x18258b640
		Virtual Method Slot: 65535

	Method: set_IsJapanese:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0258A8B0
		Ram Offset 0x18258bab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_Initialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258A380
		Ram Offset 0x18258b580
		Virtual Method Slot: 65535

	Method: set_Initialized:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0258A7F0
		Ram Offset 0x18258b9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_Version:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0258A4C0
		Ram Offset 0x18258b6c0
		Virtual Method Slot: 65535

	Method: set_Version:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0258A930
		Ram Offset 0x18258bb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_DefaultLanguage:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0258A340
		Ram Offset 0x18258b540
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02589690
		Ram Offset 0x18258a890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: StunLocalization.LocalizationSettings
			Default Value: 
	Method: LoadDefaultLanguage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025897A0
		Ram Offset 0x18258a9a0
		Virtual Method Slot: 65535

	Method: ClearLocalization:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02588F20
		Ram Offset 0x18258a120
		Virtual Method Slot: 65535

	Method: LoadLanguage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025898E0
		Ram Offset 0x18258aae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: language
			Type: System.String
			Default Value: 
	Method: LoadLanguages:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025899C0
		Ram Offset 0x18258abc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: languages
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: SetLanguage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0258A160
		Ram Offset 0x18258b360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: language
			Type: System.String
			Default Value: 
	Method: GetFilePath:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x025890C0
		Ram Offset 0x18258a2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: language
			Type: System.String
			Default Value: 
	Method: LoadLocalization:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02589B30
		Ram Offset 0x18258ad30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filePath
			Type: System.String
			Default Value: 
	Method: Log:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0258A0F0
		Ram Offset 0x18258b2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: log
			Type: System.String
			Default Value: 
	Method: LogError:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0258A010
		Ram Offset 0x18258b210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: error
			Type: System.String
			Default Value: 
	Method: LogWarning:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0258A080
		Ram Offset 0x18258b280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: warning
			Type: System.String
			Default Value: 
	Method: GetKeys:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<ProjectM.AssetGuid>
		File Offset 0x025892C0
		Ram Offset 0x18258a4c0
		Virtual Method Slot: 65535

	Method: GetValues:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.String>
		File Offset 0x02589320
		Ram Offset 0x18258a520
		Virtual Method Slot: 65535

	Method: Get:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02589380
		Ram Offset 0x18258a580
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
		File Offset 0x025893A0
		Ram Offset 0x18258a5a0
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
		File Offset 0x025895F0
		Ram Offset 0x18258a7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: ProjectM.AssetGuid
			Default Value: 