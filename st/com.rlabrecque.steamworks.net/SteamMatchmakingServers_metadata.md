Type: Steamworks.SteamMatchmakingServers:
	Base Class: 
		System.Object

	Interfaces:

	Method: RequestInternetServerList:
		Accessibility: Public
		Return Type: Steamworks.HServerListRequest
		File Offset 0x03761E20
		Ram Offset 0x183762a20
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
		File Offset 0x03761FA0
		Ram Offset 0x183762ba0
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
		File Offset 0x03761D60
		Ram Offset 0x183762960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hServerListRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: GetServerDetails:
		Accessibility: Public
		Return Type: Steamworks.gameserveritem_t
		File Offset 0x037619A0
		Ram Offset 0x1837625a0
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
		File Offset 0x03761760
		Ram Offset 0x183762360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: IsRefreshing:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03761B60
		Ram Offset 0x183762760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: GetServerCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x037618E0
		Ram Offset 0x1837624e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: PingServer:
		Accessibility: Public
		Return Type: Steamworks.HServerQuery
		File Offset 0x03761C20
		Ram Offset 0x183762820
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
		File Offset 0x037620D0
		Ram Offset 0x183762cd0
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
		File Offset 0x03761820
		Ram Offset 0x183762420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hServerQuery
			Type: Steamworks.HServerQuery
			Default Value: 