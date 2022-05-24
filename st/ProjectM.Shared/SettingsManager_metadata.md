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
		File Offset 0x00BCF060
		Ram Offset 0x180bcfc60
		Virtual Method Slot: 65535

	Method: get_EditorSettings:
		Accessibility: Public
		Return Type: ProjectM.EditorSettings
		File Offset 0x00BCEF20
		Ram Offset 0x180bcfb20
		Virtual Method Slot: 65535

	Method: get_ClientSettings:
		Accessibility: Public
		Return Type: ProjectM.ClientSettings
		File Offset 0x00BCEEE0
		Ram Offset 0x180bcfae0
		Virtual Method Slot: 65535

	Method: get_ServerHostSettings:
		Accessibility: Public
		Return Type: ProjectM.ServerHostSettings
		File Offset 0x00BCEFE0
		Ram Offset 0x180bcfbe0
		Virtual Method Slot: 65535

	Method: get_ServerVoipSettings:
		Accessibility: Public
		Return Type: ProjectM.ServerVoipSettings
		File Offset 0x00BCF020
		Ram Offset 0x180bcfc20
		Virtual Method Slot: 65535

	Method: get_GameDataSettings:
		Accessibility: Public
		Return Type: ProjectM.GameDataSettings
		File Offset 0x00BCEF60
		Ram Offset 0x180bcfb60
		Virtual Method Slot: 65535

	Method: get_ServerGameSettings:
		Accessibility: Public
		Return Type: ProjectM.ServerGameSettings
		File Offset 0x00BCEFA0
		Ram Offset 0x180bcfba0
		Virtual Method Slot: 65535

	Method: ReloadAllSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCDD00
		Ram Offset 0x180bce900
		Virtual Method Slot: 65535

	Method: TagEverythingForReload:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BCDF40
		Ram Offset 0x180bceb40
		Virtual Method Slot: 65535

	Method: ReloadVersionDataSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCDEC0
		Ram Offset 0x180bceac0
		Virtual Method Slot: 65535

	Method: ReloadClientSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCDDC0
		Ram Offset 0x180bce9c0
		Virtual Method Slot: 65535

	Method: ReloadServerSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCDE80
		Ram Offset 0x180bcea80
		Virtual Method Slot: 65535

	Method: ReloadVoipSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCDF00
		Ram Offset 0x180bceb00
		Virtual Method Slot: 65535

	Method: ReloadGameDataSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCDE40
		Ram Offset 0x180bcea40
		Virtual Method Slot: 65535

	Method: ReloadEditorSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCDE00
		Ram Offset 0x180bcea00
		Virtual Method Slot: 65535

	Method: VerifyVersionDataSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BCEBA0
		Ram Offset 0x180bcf7a0
		Virtual Method Slot: 65535

	Method: VerifyClientSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BCDFD0
		Ram Offset 0x180bcebd0
		Virtual Method Slot: 65535

	Method: VerifyServerSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BCE5B0
		Ram Offset 0x180bcf1b0
		Virtual Method Slot: 65535

	Method: VerifyVoipSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BCECF0
		Ram Offset 0x180bcf8f0
		Virtual Method Slot: 65535

	Method: VerifyGameDataSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BCE230
		Ram Offset 0x180bcee30
		Virtual Method Slot: 65535

	Method: VerifyServerGameSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BCE3F0
		Ram Offset 0x180bceff0
		Virtual Method Slot: 65535

	Method: VerifyEditorSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BCE190
		Ram Offset 0x180bced90
		Virtual Method Slot: 65535
