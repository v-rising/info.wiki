Type: Steamworks.SteamNetConnectionInfo_t:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: m_identityRemote
		Type: Steamworks.SteamNetworkingIdentity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_nUserData
		Type: System.Int64
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_hListenSocket
		Type: Steamworks.HSteamListenSocket
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_addrRemote
		Type: Steamworks.SteamNetworkingIPAddr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m__pad1
		Type: System.UInt16
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_idPOPRemote
		Type: Steamworks.SteamNetworkingPOPID
		Offset in Defining Type: 0x34
		Has Default: False

	Field: m_idPOPRelay
		Type: Steamworks.SteamNetworkingPOPID
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_eState
		Type: Steamworks.ESteamNetworkingConnectionState
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: m_eEndReason
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_szEndDebug_
		Type: System.Byte[]
		Offset in Defining Type: 0x48
		Has Default: False

	Field: m_szConnectionDescription_
		Type: System.Byte[]
		Offset in Defining Type: 0x50
		Has Default: False

	Field: m_nFlags
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: reserved
		Type: System.UInt32[]
		Offset in Defining Type: 0x60
		Has Default: False
