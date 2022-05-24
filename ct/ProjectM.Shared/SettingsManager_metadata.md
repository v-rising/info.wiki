Type: ProjectM.SettingsManager:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _InitializedVersionDataSettings
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _InitializedClientSettings
		Type: System.Boolean
		Offset in Defining Type: 0x1
		Has Default: False

	Static Field: _InitializedServerSettings
		Type: System.Boolean
		Offset in Defining Type: 0x2
		Has Default: False

	Static Field: _InitializedEditorSettings
		Type: System.Boolean
		Offset in Defining Type: 0x3
		Has Default: False

	Static Field: _InitializedGameDataSettings
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Static Field: _InitializedServerGameSettings
		Type: System.Boolean
		Offset in Defining Type: 0x5
		Has Default: False

	Static Field: _InitializedVoipSettings
		Type: System.Boolean
		Offset in Defining Type: 0x6
		Has Default: False

	Static Field: _VersionData
		Type: ProjectM.VersionDataSettings
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _EditorSettings
		Type: ProjectM.EditorSettings
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: _ClientSettings
		Type: ProjectM.ClientSettings
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: _ServerHostSettings
		Type: ProjectM.ServerHostSettings
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: _ServerVoipSettings
		Type: ProjectM.ServerVoipSettings
		Offset in Defining Type: 0x28
		Has Default: False

	Static Field: _GameDataSettings
		Type: ProjectM.GameDataSettings
		Offset in Defining Type: 0x30
		Has Default: False

	Static Field: _ServerGameSettings
		Type: ProjectM.ServerGameSettings
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_VersionData:
		Accessibility: Public
		Return Type: ProjectM.VersionDataSettings
		File Offset 0x022B2850
		Ram Offset 0x1822b3a50
		Virtual Method Slot: 65535

	Method: get_EditorSettings:
		Accessibility: Public
		Return Type: ProjectM.EditorSettings
		File Offset 0x022B2710
		Ram Offset 0x1822b3910
		Virtual Method Slot: 65535

	Method: get_ClientSettings:
		Accessibility: Public
		Return Type: ProjectM.ClientSettings
		File Offset 0x022B26D0
		Ram Offset 0x1822b38d0
		Virtual Method Slot: 65535

	Method: get_ServerHostSettings:
		Accessibility: Public
		Return Type: ProjectM.ServerHostSettings
		File Offset 0x022B27D0
		Ram Offset 0x1822b39d0
		Virtual Method Slot: 65535

	Method: get_ServerVoipSettings:
		Accessibility: Public
		Return Type: ProjectM.ServerVoipSettings
		File Offset 0x022B2810
		Ram Offset 0x1822b3a10
		Virtual Method Slot: 65535

	Method: get_GameDataSettings:
		Accessibility: Public
		Return Type: ProjectM.GameDataSettings
		File Offset 0x022B2750
		Ram Offset 0x1822b3950
		Virtual Method Slot: 65535

	Method: get_ServerGameSettings:
		Accessibility: Public
		Return Type: ProjectM.ServerGameSettings
		File Offset 0x022B2790
		Ram Offset 0x1822b3990
		Virtual Method Slot: 65535

	Method: ReloadAllSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B14F0
		Ram Offset 0x1822b26f0
		Virtual Method Slot: 65535

	Method: TagEverythingForReload:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022B1730
		Ram Offset 0x1822b2930
		Virtual Method Slot: 65535

	Method: ReloadVersionDataSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B16B0
		Ram Offset 0x1822b28b0
		Virtual Method Slot: 65535

	Method: ReloadClientSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B15B0
		Ram Offset 0x1822b27b0
		Virtual Method Slot: 65535

	Method: ReloadServerSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B1670
		Ram Offset 0x1822b2870
		Virtual Method Slot: 65535

	Method: ReloadVoipSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B16F0
		Ram Offset 0x1822b28f0
		Virtual Method Slot: 65535

	Method: ReloadGameDataSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B1630
		Ram Offset 0x1822b2830
		Virtual Method Slot: 65535

	Method: ReloadEditorSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B15F0
		Ram Offset 0x1822b27f0
		Virtual Method Slot: 65535

	Method: VerifyVersionDataSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022B2390
		Ram Offset 0x1822b3590
		Virtual Method Slot: 65535

	Method: VerifyClientSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022B17C0
		Ram Offset 0x1822b29c0
		Virtual Method Slot: 65535

	Method: VerifyServerSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022B1DA0
		Ram Offset 0x1822b2fa0
		Virtual Method Slot: 65535

	Method: VerifyVoipSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022B24E0
		Ram Offset 0x1822b36e0
		Virtual Method Slot: 65535

	Method: VerifyGameDataSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022B1A20
		Ram Offset 0x1822b2c20
		Virtual Method Slot: 65535

	Method: VerifyServerGameSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022B1BE0
		Ram Offset 0x1822b2de0
		Virtual Method Slot: 65535

	Method: VerifyEditorSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022B1980
		Ram Offset 0x1822b2b80
		Virtual Method Slot: 65535
