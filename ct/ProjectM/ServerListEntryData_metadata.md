Type: ProjectM.Auth.ServerListEntryData:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		ProjectM.Auth.ServerListEntryData/WeightData

	Field: Priority
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: IsRecommended
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Field: HasIP
		Type: System.Boolean
		Offset in Defining Type: 0x5
		Has Default: False

	Field: IpAddressInt
		Type: System.UInt32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: IpAddress
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: GamePort
		Type: System.UInt16
		Offset in Defining Type: 0x18
		Has Default: False

	Field: QueryPort
		Type: System.UInt16
		Offset in Defining Type: 0x1A
		Has Default: False

	Field: Name
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: GameMode
		Type: ProjectM.GameModeType
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SessionId
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CurrentPlayers
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MaxPlayers
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: FriendsPlaying
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Field: IsPasswordProtected
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: IsFavorited
		Type: System.Boolean
		Offset in Defining Type: 0x49
		Has Default: False

	Field: IsDedicated
		Type: System.Boolean
		Offset in Defining Type: 0x4A
		Has Default: False

	Field: Ping
		Type: System.Int32
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: ExtendedData
		Type: System.Nullable`1<ProjectM.Auth.ServerListExtendedData>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: IsOfficial
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: IsSecure
		Type: System.Boolean
		Offset in Defining Type: 0x59
		Has Default: False

	Field: Tags
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: SteamVersion
		Type: System.Int32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: ActivityLevel
		Type: ProjectM.Network.ServerActivityLevel
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: IsHardCore
		Type: System.Boolean
		Offset in Defining Type: 0x6D
		Has Default: False

	Field: PreviouslyPlayed
		Type: System.Boolean
		Offset in Defining Type: 0x6E
		Has Default: False

	Field: HasStandardSettings
		Type: System.Boolean
		Offset in Defining Type: 0x6F
		Has Default: False

	Field: ClanSize
		Type: System.Int32
		Offset in Defining Type: 0x70
		Has Default: False

	Field: IsOld
		Type: System.Boolean
		Offset in Defining Type: 0x74
		Has Default: False

	Field: DebugData
		Type: ProjectM.Auth.ServerListEntryData/WeightData
		Offset in Defining Type: 0x78
		Has Default: False
