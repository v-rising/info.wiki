Type: Steamworks.SteamNetworkingSockets:
	Base Class: 
		System.Object

	Interfaces:

	Method: ConnectByIPAddress:
		Accessibility: Public
		Return Type: Steamworks.HSteamNetConnection
		File Offset 0x037624F0
		Ram Offset 0x1837630f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: address
			Type: Steamworks.SteamNetworkingIPAddr
			Default Value: 
		Parameter 1:
			Name: nOptions
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: pOptions
			Type: Steamworks.SteamNetworkingConfigValue_t[]
			Default Value: 
	Method: ConnectP2P:
		Accessibility: Public
		Return Type: Steamworks.HSteamNetConnection
		File Offset 0x03762670
		Ram Offset 0x183763270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identityRemote
			Type: Steamworks.SteamNetworkingIdentity
			Default Value: 
		Parameter 1:
			Name: nRemoteVirtualPort
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: nOptions
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: pOptions
			Type: Steamworks.SteamNetworkingConfigValue_t[]
			Default Value: 
	Method: CloseConnection:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037623B0
		Ram Offset 0x183762fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hPeer
			Type: Steamworks.HSteamNetConnection
			Default Value: 
		Parameter 1:
			Name: nReason
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: pszDebug
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: bEnableLinger
			Type: System.Boolean
			Default Value: 