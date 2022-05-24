Type: Steamworks.SteamMatchmakingServers:
	Base Class: 
		System.Object

	Interfaces:

	Method: RequestInternetServerList:
		Accessibility: Public
		Return Type: Steamworks.HServerListRequest
		File Offset 0x04F1CD90
		Ram Offset 0x184f1df90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: iApp
			Type: Steamworks.AppId_t
			Default Value: 
		Parameter 1:
			Name: ppchFilters
			Type: Steamworks.MatchMakingKeyValuePair_t[]
			Default Value: 
		Parameter 2:
			Name: nFilters
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: pRequestServersResponse
			Type: Steamworks.ISteamMatchmakingServerListResponse
			Default Value: 
	Method: RequestLANServerList:
		Accessibility: Public
		Return Type: Steamworks.HServerListRequest
		File Offset 0x04F1CF10
		Ram Offset 0x184f1e110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: iApp
			Type: Steamworks.AppId_t
			Default Value: 
		Parameter 1:
			Name: pRequestServersResponse
			Type: Steamworks.ISteamMatchmakingServerListResponse
			Default Value: 
	Method: ReleaseRequest:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1CCD0
		Ram Offset 0x184f1ded0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hServerListRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: GetServerDetails:
		Accessibility: Public
		Return Type: Steamworks.gameserveritem_t
		File Offset 0x04F1C910
		Ram Offset 0x184f1db10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
		Parameter 1:
			Name: iServer
			Type: System.Int32
			Default Value: 
	Method: CancelQuery:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1C6D0
		Ram Offset 0x184f1d8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: IsRefreshing:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F1CAD0
		Ram Offset 0x184f1dcd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: GetServerCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F1C850
		Ram Offset 0x184f1da50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: PingServer:
		Accessibility: Public
		Return Type: Steamworks.HServerQuery
		File Offset 0x04F1CB90
		Ram Offset 0x184f1dd90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unIP
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: usPort
			Type: System.UInt16
			Default Value: 
		Parameter 2:
			Name: pRequestServersResponse
			Type: Steamworks.ISteamMatchmakingPingResponse
			Default Value: 
	Method: ServerRules:
		Accessibility: Public
		Return Type: Steamworks.HServerQuery
		File Offset 0x04F1D040
		Ram Offset 0x184f1e240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unIP
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: usPort
			Type: System.UInt16
			Default Value: 
		Parameter 2:
			Name: pRequestServersResponse
			Type: Steamworks.ISteamMatchmakingRulesResponse
			Default Value: 
	Method: CancelServerQuery:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1C790
		Ram Offset 0x184f1d990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hServerQuery
			Type: Steamworks.HServerQuery
			Default Value: 