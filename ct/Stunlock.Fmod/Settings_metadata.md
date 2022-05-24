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
		File Offset 0x02FF9D30
		Ram Offset 0x182ffaf30
		Virtual Method Slot: 65535

	Method: get_SourceProjectPath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_SourceProjectPath:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_SourceBankPath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_SourceBankPath:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: GetParent:
		Accessibility: Public
		Return Type: Stunlock.Fmod.FMODPlatform
		File Offset 0x02FF9230
		Ram Offset 0x182ffa430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: HasSetting:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0194F240
		Ram Offset 0x181950440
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
		File Offset 0x0194EF50
		Ram Offset 0x181950150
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
		File Offset 0x0194F400
		Ram Offset 0x181950600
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
		File Offset 0x0194F320
		Ram Offset 0x181950520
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
		File Offset 0x02FF94A0
		Ram Offset 0x182ffa6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: IsOverlayEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02FF9520
		Ram Offset 0x182ffa720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: GetRealChannels:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02FF92A0
		Ram Offset 0x182ffa4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: GetVirtualChannels:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02FF9420
		Ram Offset 0x182ffa620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: GetSpeakerMode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02FF93A0
		Ram Offset 0x182ffa5a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: GetSampleRate:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02FF9320
		Ram Offset 0x182ffa520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: GetBankPlatform:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02FF9180
		Ram Offset 0x182ffa380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platform
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02FF9840
		Ram Offset 0x182ffaa40
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02FF95B0
		Ram Offset 0x182ffa7b0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535
