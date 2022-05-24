Type: Steamworks.SteamGameServerNetworkingSockets:
	Base Class: 
		System.Object

	Interfaces:

	Method: CreateListenSocketIP:
		Accessibility: Public
		Return Type: Steamworks.HSteamListenSocket
		File Offset 0x04F1A220
		Ram Offset 0x184f1b420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localAddress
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
	Method: CreateListenSocketP2P:
		Accessibility: Public
		Return Type: Steamworks.HSteamListenSocket
		File Offset 0x04F1A4C0
		Ram Offset 0x184f1b6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nLocalVirtualPort
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: nOptions
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: pOptions
			Type: Steamworks.SteamNetworkingConfigValue_t[]
			Default Value: 
	Method: AcceptConnection:
		Accessibility: Public
		Return Type: Steamworks.EResult
		File Offset 0x04F19D80
		Ram Offset 0x184f1af80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hConn
			Type: Steamworks.HSteamNetConnection
			Default Value: 
	Method: CloseConnection:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F19F00
		Ram Offset 0x184f1b100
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
	Method: CloseListenSocket:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F1A040
		Ram Offset 0x184f1b240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hSocket
			Type: Steamworks.HSteamListenSocket
			Default Value: 
	Method: CreateHostedDedicatedServerListenSocket:
		Accessibility: Public
		Return Type: Steamworks.HSteamListenSocket
		File Offset 0x04F1A100
		Ram Offset 0x184f1b300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nLocalVirtualPort
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: nOptions
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: pOptions
			Type: Steamworks.SteamNetworkingConfigValue_t[]
			Default Value: 
	Method: BeginAsyncRequestFakeIP:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F19E40
		Ram Offset 0x184f1b040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nNumPorts
			Type: System.Int32
			Default Value: 
	Method: GetFakeIP:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1A5E0
		Ram Offset 0x184f1b7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: idxFirstPort
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: pInfo
			Type: Steamworks.SteamNetworkingFakeIPResult_t
			Default Value: 
	Method: CreateListenSocketP2PFakeIP:
		Accessibility: Public
		Return Type: Steamworks.HSteamListenSocket
		File Offset 0x04F1A3A0
		Ram Offset 0x184f1b5a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: idxFakePort
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: nOptions
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: pOptions
			Type: Steamworks.SteamNetworkingConfigValue_t[]
			Default Value: 