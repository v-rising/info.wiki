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
		Default Value: VRisingServer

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
		Default Value: 41258

	Static Field: Date
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2022-05-19 12:26 UTC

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
		Default Value: 0.0.41258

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
		File Offset 0x04B24A80
		Ram Offset 0x184b25680
		Virtual Method Slot: 65535

	Method: GetVersionData:
		Accessibility: Public
		Return Type: GameVersionData
		File Offset 0x04B24B80
		Ram Offset 0x184b25780
		Virtual Method Slot: 65535

	Method: TryInitializePersistenceVersion:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B259C0
		Ram Offset 0x184b265c0
		Virtual Method Slot: 65535

	Method: GetGameVersion:
		Accessibility: Public
		Return Type: GameVersion
		File Offset 0x04B247E0
		Ram Offset 0x184b253e0
		Virtual Method Slot: 65535

	Method: GetNetworkVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04B248E0
		Ram Offset 0x184b254e0
		Virtual Method Slot: 65535

	Method: GetDateStringUTC:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04B246B0
		Ram Offset 0x184b252b0
		Virtual Method Slot: 65535

	Method: GetDateStringUTCShort:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04B24630
		Ram Offset 0x184b25230
		Virtual Method Slot: 65535

	Method: GetBuildMode:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04B245B0
		Ram Offset 0x184b251b0
		Virtual Method Slot: 65535

	Method: get_IsEditor:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B25EB0
		Ram Offset 0x184b26ab0
		Virtual Method Slot: 65535

	Method: GenerateData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B24050
		Ram Offset 0x184b24c50
		Virtual Method Slot: 65535

	Method: IsDedicatedServer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B25920
		Ram Offset 0x184b26520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: forceReloadEditorSettings
			Type: System.Boolean
			Default Value: 
	Method: IsDedicatedClient:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B25880
		Ram Offset 0x184b26480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: forceReloadEditorSettings
			Type: System.Boolean
			Default Value: 
	Method: GetApplicationType:
		Accessibility: Public
		Return Type: ProjectM.ApplicationType
		File Offset 0x04B24550
		Ram Offset 0x184b25150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: forceReloadEditorSettings
			Type: System.Boolean
			Default Value: 
	Method: ApplicationConversionTargetToApplicationType:
		Accessibility: Public
		Return Type: ProjectM.ApplicationType
		File Offset 0x04B23F70
		Ram Offset 0x184b24b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: applicationConversionTarget
			Type: ProjectM.ApplicationConversionTarget
			Default Value: 
	Method: GetDate:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04B24750
		Ram Offset 0x184b25350
		Virtual Method Slot: 65535

	Method: GetMeta:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04B24860
		Ram Offset 0x184b25460
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B25E40
		Ram Offset 0x184b26a40
		Virtual Method Slot: 65535
