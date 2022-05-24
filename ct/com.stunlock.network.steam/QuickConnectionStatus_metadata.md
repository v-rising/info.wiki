Type: Stunlock.Network.Steam.Wrapper.QuickConnectionStatus:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: ConnectionState
		Type: Steamworks.ESteamNetworkingConnectionState
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Ping
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ConnectionQualityLocal
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ConnectionQualityRemote
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: OutPacketsPerSec
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: OutBytesPerSec
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: InPacketsPerSec
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: InBytesPerSec
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: SendRate
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PendingBytesUnreliable
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: PendingBytesReliable
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: IsValid
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False
