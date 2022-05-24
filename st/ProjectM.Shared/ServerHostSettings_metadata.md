Type: ProjectM.ServerHostSettings:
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

	Field: Name
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Description
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Port
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: QueryPort
		Type: System.Int32
		Offset in Defining Type: 0x34
		Has Default: False

	Field: Address
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MaxConnectedUsers
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: MaxConnectedAdmins
		Type: System.Int32
		Offset in Defining Type: 0x44
		Has Default: False

	Field: MinFreeSlotsNeededForNewUsers
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ServerFps
		Type: System.Int32
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: AIUpdatesPerFrame
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Password
		Type: System.String
		Offset in Defining Type: 0x58
		Has Default: False

	Field: Secure
		Type: System.Boolean
		Offset in Defining Type: 0x60
		Has Default: False

	Field: ListOnMasterServer
		Type: System.Boolean
		Offset in Defining Type: 0x61
		Has Default: False

	Field: ServerBranch
		Type: System.String
		Offset in Defining Type: 0x68
		Has Default: False

	Field: GameSettingsPreset
		Type: System.String
		Offset in Defining Type: 0x70
		Has Default: False

	Field: SaveName
		Type: System.String
		Offset in Defining Type: 0x78
		Has Default: False

	Field: AutoSaveCount
		Type: System.Int32
		Offset in Defining Type: 0x80
		Has Default: False

	Field: AutoSaveInterval
		Type: System.Int32
		Offset in Defining Type: 0x84
		Has Default: False

	Field: PersistenceDebuggingEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x88
		Has Default: False

	Field: GiveStarterItems
		Type: System.Boolean
		Offset in Defining Type: 0x89
		Has Default: False

	Field: LogAllNetworkEvents
		Type: System.Boolean
		Offset in Defining Type: 0x8A
		Has Default: False

	Field: LogAdminEvents
		Type: System.Boolean
		Offset in Defining Type: 0x8B
		Has Default: False

	Field: LogDebugEvents
		Type: System.Boolean
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: AdminOnlyDebugEvents
		Type: System.Boolean
		Offset in Defining Type: 0x8D
		Has Default: False

	Field: EveryoneIsAdmin
		Type: System.Boolean
		Offset in Defining Type: 0x8E
		Has Default: False

	Field: DisableDebugEvents
		Type: System.Boolean
		Offset in Defining Type: 0x8F
		Has Default: False

	Field: EnableDangerousDebugEvents
		Type: System.Boolean
		Offset in Defining Type: 0x90
		Has Default: False

	Field: TrackArchetypeCreationsOnStartup
		Type: System.Boolean
		Offset in Defining Type: 0x91
		Has Default: False

	Field: ServerStartTimeOffset
		Type: System.Double
		Offset in Defining Type: 0x98
		Has Default: False

	Field: NetworkVersionOverride
		Type: System.Int32
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: PersistenceVersionOverride
		Type: System.Int32
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: UseTeleportPlayersOutOfCollisionFix
		Type: System.Boolean
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: DiscoveryResponseLevel
		Type: ProjectM.DiscoveryResponseLevel
		Offset in Defining Type: 0xAC
		Has Default: False

	Field: API
		Type: ProjectM.WebApiSettings
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BC3BE0
		Ram Offset 0x180bc47e0
		Virtual Method Slot: 65535

	Method: HasPassword:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BC3AB0
		Ram Offset 0x180bc46b0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BC3AD0
		Ram Offset 0x180bc46d0
		Virtual Method Slot: 65535
