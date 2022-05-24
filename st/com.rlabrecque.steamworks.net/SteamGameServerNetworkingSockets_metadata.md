Type: Steamworks.SteamGameServerNetworkingSockets:
	Base Class: 
		System.Object

	Interfaces:

	Method: CreateListenSocketIP:
		Accessibility: Public
		Return Type: Steamworks.HSteamListenSocket
		File Offset 0x0375F2B0
		Ram Offset 0x18375feb0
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
		File Offset 0x0375F550
		Ram Offset 0x183760150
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
		File Offset 0x0375EE10
		Ram Offset 0x18375fa10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hConn
			Type: Steamworks.HSteamNetConnection
			Default Value: 
	Method: CloseConnection:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0375EF90
		Ram Offset 0x18375fb90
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
		File Offset 0x0375F0D0
		Ram Offset 0x18375fcd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hSocket
			Type: Steamworks.HSteamListenSocket
			Default Value: 
	Method: CreateHostedDedicatedServerListenSocket:
		Accessibility: Public
		Return Type: Steamworks.HSteamListenSocket
		File Offset 0x0375F190
		Ram Offset 0x18375fd90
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
		File Offset 0x0375EED0
		Ram Offset 0x18375fad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nNumPorts
			Type: System.Int32
			Default Value: 
	Method: GetFakeIP:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0375F670
		Ram Offset 0x183760270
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
		File Offset 0x0375F430
		Ram Offset 0x183760030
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