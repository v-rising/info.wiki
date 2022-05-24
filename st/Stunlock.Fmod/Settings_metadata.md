Type: Stunlock.Fmod.Settings:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Nested Types:
		Stunlock.Fmod.Settings/<>c__DisplayClass38_0`1
		Stunlock.Fmod.Settings/<>c__DisplayClass39_0`2
		Stunlock.Fmod.Settings/<>c__DisplayClass40_0`2
		Stunlock.Fmod.Settings/<>c__DisplayClass41_0`1

	Static Field: SettingsAssetName
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: FMODStudioSettings

	Static Field: instance
		Type: Stunlock.Fmod.Settings
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SwitchSettingsMigration
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HasSourceProject
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: HasPlatforms
		Type: System.Boolean
		Offset in Defining Type: 0x1A
		Has Default: False

	Field: sourceProjectPath
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: sourceBankPath
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SourceBankPathUnformatted
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: AutomaticEventLoading
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: BankLoadType
		Type: Stunlock.Fmod.BankLoadType
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: AutomaticSampleLoading
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: EncryptionKey
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ImportType
		Type: Stunlock.Fmod.ImportType
		Offset in Defining Type: 0x50
		Has Default: False

	Field: TargetAssetPath
		Type: System.String
		Offset in Defining Type: 0x58
		Has Default: False

	Field: LoggingLevel
		Type: FMOD.DEBUG_FLAGS
		Offset in Defining Type: 0x60
		Has Default: False

	Field: SpeakerModeSettings
		Type: System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: SampleRateSettings
		Type: System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: LiveUpdateSettings
		Type: System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: OverlaySettings
		Type: System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: LoggingSettings
		Type: System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: BankDirectorySettings
		Type: System.Collections.Generic.List`1<Stunlock.Fmod.PlatformStringSetting>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: VirtualChannelSettings
		Type: System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: RealChannelSettings
		Type: System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: Plugins
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: MasterBanks
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: Banks
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: BanksToLoad
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: LiveUpdatePort
		Type: System.UInt16
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: EnableMemoryTracking
		Type: System.Boolean
		Offset in Defining Type: 0xCA
		Has Default: False

	Method: get_Instance:
		Accessibility: Public
		Return Type: Stunlock.Fmod.Settings
		File Offset 0x015DEE10
		Ram Offset 0x1815dfa10
		Virtual Method Slot: 65535

	Method: get_SourceProjectPath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_SourceProjectPath:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_SourceBankPath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_SourceBankPath:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879270
		Ram Offset 0x180879e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: GetParent:
		Accessibility: Public
		Return Type: Stunlock.Fmod.FMODPlatform
		File Offset 0x015DE310
		Ram Offset 0x1815def10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: HasSetting:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02009ED0
		Ram Offset 0x18200aad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: list
			Type: System.Collections.Generic.List`1<T>
			Default Value: 
		Parameter 1:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: GetSetting:
		Accessibility: Public
		Return Type: U
		File Offset 0x02009BE0
		Ram Offset 0x18200a7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: list
			Type: System.Collections.Generic.List`1<T>
			Default Value: 
		Parameter 1:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
		Parameter 2:
			Name: def
			Type: U
			Default Value: 
	Method: SetSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0200A090
		Ram Offset 0x18200ac90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: list
			Type: System.Collections.Generic.List`1<T>
			Default Value: 
		Parameter 1:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
		Parameter 2:
			Name: value
			Type: U
			Default Value: 
	Method: RemoveSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02009FB0
		Ram Offset 0x18200abb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: list
			Type: System.Collections.Generic.List`1<T>
			Default Value: 
		Parameter 1:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: IsLiveUpdateEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015DE580
		Ram Offset 0x1815df180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: IsOverlayEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015DE600
		Ram Offset 0x1815df200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: GetRealChannels:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x015DE380
		Ram Offset 0x1815def80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: GetVirtualChannels:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x015DE500
		Ram Offset 0x1815df100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: GetSpeakerMode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x015DE480
		Ram Offset 0x1815df080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: GetSampleRate:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x015DE400
		Ram Offset 0x1815df000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: GetBankPlatform:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x015DE260
		Ram Offset 0x1815dee60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x015DE920
		Ram Offset 0x1815df520
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x015DE690
		Ram Offset 0x1815df290
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535
