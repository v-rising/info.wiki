Type: GameVersionUtils:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _GameVersionData
		Type: GameVersionData
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: Name
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: VRising

	Static Field: Major
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: Minor
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: Revision
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 41283

	Static Field: Date
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2022-05-20 10:08 UTC

	Static Field: Meta
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: Build

	Static Field: ModString
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value:  (m)

	Static Field: VersionString
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.0.41283

	Static Field: _PersistenceVersion
		Type: System.Nullable`1<System.Int32>
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _ApplicationType
		Type: ProjectM.ApplicationType
		Offset in Defining Type: 0x10
		Has Default: False

	Method: GetOrLoadPersistenceVersion:
		Accessibility: Public
		Return Type: ProjectM.PersistenceVersion
		File Offset 0x029E1F20
		Ram Offset 0x1829e3120
		Virtual Method Slot: 65535

	Method: GetVersionData:
		Accessibility: Public
		Return Type: GameVersionData
		File Offset 0x029E2020
		Ram Offset 0x1829e3220
		Virtual Method Slot: 65535

	Method: TryInitializePersistenceVersion:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029E2E60
		Ram Offset 0x1829e4060
		Virtual Method Slot: 65535

	Method: GetGameVersion:
		Accessibility: Public
		Return Type: GameVersion
		File Offset 0x029E1C80
		Ram Offset 0x1829e2e80
		Virtual Method Slot: 65535

	Method: GetNetworkVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x029E1D80
		Ram Offset 0x1829e2f80
		Virtual Method Slot: 65535

	Method: GetDateStringUTC:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x029E1B50
		Ram Offset 0x1829e2d50
		Virtual Method Slot: 65535

	Method: GetDateStringUTCShort:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x029E1AD0
		Ram Offset 0x1829e2cd0
		Virtual Method Slot: 65535

	Method: GetBuildMode:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x029E1A50
		Ram Offset 0x1829e2c50
		Virtual Method Slot: 65535

	Method: get_IsEditor:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x029E3350
		Ram Offset 0x1829e4550
		Virtual Method Slot: 65535

	Method: GenerateData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029E14F0
		Ram Offset 0x1829e26f0
		Virtual Method Slot: 65535

	Method: IsDedicatedServer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x029E2DC0
		Ram Offset 0x1829e3fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: forceReloadEditorSettings
			Type: System.Boolean
			Default Value: 
	Method: IsDedicatedClient:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x029E2D20
		Ram Offset 0x1829e3f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: forceReloadEditorSettings
			Type: System.Boolean
			Default Value: 
	Method: GetApplicationType:
		Accessibility: Public
		Return Type: ProjectM.ApplicationType
		File Offset 0x029E19F0
		Ram Offset 0x1829e2bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: forceReloadEditorSettings
			Type: System.Boolean
			Default Value: 
	Method: ApplicationConversionTargetToApplicationType:
		Accessibility: Public
		Return Type: ProjectM.ApplicationType
		File Offset 0x029E1410
		Ram Offset 0x1829e2610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: applicationConversionTarget
			Type: ProjectM.ApplicationConversionTarget
			Default Value: 
	Method: GetDate:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x029E1BF0
		Ram Offset 0x1829e2df0
		Virtual Method Slot: 65535

	Method: GetMeta:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x029E1D00
		Ram Offset 0x1829e2f00
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029E32E0
		Ram Offset 0x1829e44e0
		Virtual Method Slot: 65535
