Type: ProjectM.EditorSettings:
	Base Class: 
		ProjectM.Shared.SettingsBase

	Interfaces:

	Static Field: DefaultPath
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: LocalPath
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Field: CreateServer
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CreateClient
		Type: System.Boolean
		Offset in Defining Type: 0x21
		Has Default: False

	Field: AutoConnect
		Type: System.Boolean
		Offset in Defining Type: 0x22
		Has Default: False

	Field: Address
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: UseLidgrenNetwork
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: FallbackToLidgrenOnFailure
		Type: System.Boolean
		Offset in Defining Type: 0x31
		Has Default: False

	Field: IgnoreSteamInitializationFailure
		Type: System.Boolean
		Offset in Defining Type: 0x32
		Has Default: False

	Field: AllowSkipAuth
		Type: System.Boolean
		Offset in Defining Type: 0x33
		Has Default: False

	Field: ConnectPassword
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: SimulatedLatencyMs
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: SimulatedVariationMs
		Type: System.Int32
		Offset in Defining Type: 0x44
		Has Default: False

	Field: SimulatedLossPercent
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: SimulatedDuplicatePercent
		Type: System.Int32
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: ClientWorldToView
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ClientCount
		Type: System.Int32
		Offset in Defining Type: 0x54
		Has Default: False

	Field: GlobalSystemVersionStartValue
		Type: System.Int64
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ApplicationConversionTarget
		Type: ProjectM.ApplicationConversionTarget
		Offset in Defining Type: 0x60
		Has Default: False

	Field: ClearTutorialObjectives
		Type: System.Boolean
		Offset in Defining Type: 0x64
		Has Default: False

	Field: RandomizeGenderAtStartup
		Type: System.Boolean
		Offset in Defining Type: 0x65
		Has Default: False

	Field: SkipIntroAnimations
		Type: System.Boolean
		Offset in Defining Type: 0x66
		Has Default: False

	Field: SkipLoadingScreen
		Type: System.Boolean
		Offset in Defining Type: 0x67
		Has Default: False

	Field: SkipCharacterCreation
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: AutoSave
		Type: System.Boolean
		Offset in Defining Type: 0x69
		Has Default: False

	Field: SaveOnExit
		Type: System.Boolean
		Offset in Defining Type: 0x6A
		Has Default: False

	Field: LoadSaveOnStart
		Type: System.Boolean
		Offset in Defining Type: 0x6B
		Has Default: False

	Field: LoadAllChunksOnStartup
		Type: System.Boolean
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: WaitForAllChunksToLoad
		Type: System.Boolean
		Offset in Defining Type: 0x6D
		Has Default: False

	Field: LoadInitialChunksSynchronously
		Type: System.Boolean
		Offset in Defining Type: 0x6E
		Has Default: False

	Field: AIDebugEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x6F
		Has Default: False

	Field: AIForceFrameSkip
		Type: System.Int32
		Offset in Defining Type: 0x70
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B69930
		Ram Offset 0x183b6ab30
		Virtual Method Slot: 65535

	Method: get_ServerConnectAddress:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03B69A50
		Ram Offset 0x183b6ac50
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B69820
		Ram Offset 0x183b6aa20
		Virtual Method Slot: 65535
