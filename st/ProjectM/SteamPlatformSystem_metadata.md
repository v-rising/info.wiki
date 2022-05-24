Type: ProjectM.Auth.SteamPlatformSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate
		ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate
		ProjectM.Auth.SteamPlatformSystem/PlatformError
		ProjectM.Auth.SteamPlatformSystem/RequestServerListOptions
		ProjectM.Auth.SteamPlatformSystem/CommandLineData
		ProjectM.Auth.SteamPlatformSystem/CommandLineConnectData
		ProjectM.Auth.SteamPlatformSystem/PingRequest
		ProjectM.Auth.SteamPlatformSystem/<>c__DisplayClass63_0

	Static Field: STEAM_LOG_LEVEL
		Type: Steamworks.ESteamNetworkingSocketsDebugOutputType
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Field: _InitState
		Type: ProjectM.Auth.PlatformInitState
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InitDone
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: _AppID
		Type: Steamworks.AppId_t
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _UserID
		Type: Steamworks.CSteamID
		Offset in Defining Type: 0x24
		Has Default: False

	Field: _AuthSessionTicket
		Type: System.Byte[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _AppTicketDownloadBuffer
		Type: System.Byte[]
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _PcbTicketSize
		Type: System.UInt32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _IsClient
		Type: System.Boolean
		Offset in Defining Type: 0x44
		Has Default: False

	Field: _IsServer
		Type: System.Boolean
		Offset in Defining Type: 0x45
		Has Default: False

	Field: _ClientInitSuccess
		Type: System.Boolean
		Offset in Defining Type: 0x46
		Has Default: False

	Field: _ServerInitSuccess
		Type: System.Boolean
		Offset in Defining Type: 0x47
		Has Default: False

	Field: _NetworkingInitSuccess
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ServerPolicyResponse
		Type: System.Boolean
		Offset in Defining Type: 0x49
		Has Default: False

	Field: _GetAuthSessionTicketResponse
		Type: Steamworks.Callback`1<Steamworks.GetAuthSessionTicketResponse_t>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ValidateAuthTicketResponse
		Type: Steamworks.Callback`1<Steamworks.ValidateAuthTicketResponse_t>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _OnGameRichPresenceJoinRequested
		Type: Steamworks.Callback`1<Steamworks.GameRichPresenceJoinRequested_t>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _OnGetAuthSessionTicketResponse
		Type: System.Action`4<System.Boolean,Steamworks.EResult,System.Byte[],Steamworks.CSteamID>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _CallbackSteamServersConnected
		Type: Steamworks.Callback`1<Steamworks.SteamServersConnected_t>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _CallbackSteamServersDisconnected
		Type: Steamworks.Callback`1<Steamworks.SteamServersDisconnected_t>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _CallbackPolicyResponse
		Type: Steamworks.Callback`1<Steamworks.GSPolicyResponse_t>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _OnEncryptedAppTicketResponseCallResult
		Type: Steamworks.CallResult`1<Steamworks.EncryptedAppTicketResponse_t>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: OnAuthSessionResponse
		Type: ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate
		Offset in Defining Type: 0x90
		Has Default: False

	Field: OnNewLaunchParamsReceived
		Type: ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate
		Offset in Defining Type: 0x98
		Has Default: False

	Field: APP_ID
		Type: Steamworks.AppId_t
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: APP_ID_SERVER
		Type: Steamworks.AppId_t
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: _AuthTicketHandle
		Type: Steamworks.HAuthTicket
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _SteamServerConnected
		Type: System.Boolean
		Offset in Defining Type: 0xAC
		Has Default: False

	Field: _BranchName
		Type: System.String
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _ServerListResponse
		Type: Steamworks.ISteamMatchmakingServerListResponse
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _PingResponse
		Type: Steamworks.ISteamMatchmakingPingResponse
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _PlayersResponse
		Type: Steamworks.ISteamMatchmakingPlayersResponse
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _RulesResponse
		Type: Steamworks.ISteamMatchmakingRulesResponse
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _EOS
		Type: ProjectM.Auth.EOSPlatform
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _OnServerResponse
		Type: System.Action`1<ProjectM.Auth.ServerListEntryData>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _OnRefreshComplete
		Type: System.Action`1<Steamworks.EMatchMakingServerResponse>
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _QueuedPingRequests
		Type: System.Collections.Generic.Queue`1<ProjectM.Auth.SteamPlatformSystem/PingRequest>
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _ServerRulesHandle
		Type: Steamworks.HServerQuery
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _OnPingComplete
		Type: System.Action`1<ProjectM.Auth.ServerListEntryData>
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _PingQuery
		Type: Steamworks.HServerQuery
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _OnRulesResponded
		Type: System.Action`2<System.String,System.String>
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _OnRulesRefreshedCompleted
		Type: System.Action
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _OnRulesFailedToRespond
		Type: System.Action
		Offset in Defining Type: 0x120
		Has Default: False

	Method: get_UserID:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x01D7EA80
		Ram Offset 0x181d7f680
		Virtual Method Slot: 65535

	Method: get_AuthSessionTicket:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: get_ServerReady:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04BA5150
		Ram Offset 0x184ba5d50
		Virtual Method Slot: 65535

	Method: add_OnAuthSessionResponse:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA4FE0
		Ram Offset 0x184ba5be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate
			Default Value: 
	Method: remove_OnAuthSessionResponse:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA5160
		Ram Offset 0x184ba5d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate
			Default Value: 
	Method: add_OnNewLaunchParamsReceived:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA5080
		Ram Offset 0x184ba5c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate
			Default Value: 
	Method: remove_OnNewLaunchParamsReceived:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA5200
		Ram Offset 0x184ba5e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate
			Default Value: 
	Method: get_LogHeader:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04BA5120
		Ram Offset 0x184ba5d20
		Virtual Method Slot: 65535

	Method: GetSystem:
		Accessibility: Public
		Return Type: ProjectM.Auth.SteamPlatformSystem
		File Offset 0x04B9F350
		Ram Offset 0x184b9ff50
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B9F420
		Ram Offset 0x184ba0020
		Virtual Method Slot: 5

	Method: TryInitSocketNetworking:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04BA4D90
		Ram Offset 0x184ba5990
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B9F650
		Ram Offset 0x184ba0250
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 6

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BA15B0
		Ram Offset 0x184ba21b0
		Virtual Method Slot: 13

	Method: TryInitServer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04BA4680
		Ram Offset 0x184ba5280
		Virtual Method Slot: 65535

	Method: TryInitClient:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04BA3920
		Ram Offset 0x184ba4520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: initState
			Type: ProjectM.Auth.PlatformInitState
			Default Value: 
	Method: OnPingFailedResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B9FD50
		Ram Offset 0x184ba0950
		Virtual Method Slot: 65535

	Method: OnPingResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B9FE40
		Ram Offset 0x184ba0a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: server
			Type: Steamworks.gameserveritem_t
			Default Value: 
	Method: GetNotificationPosition:
		Accessibility: Private
		Return Type: Steamworks.ENotificationPosition
		File Offset 0x04B9F260
		Ram Offset 0x184b9fe60
		Virtual Method Slot: 65535

	Method: OnGetAuthSessionTicketResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B9FB90
		Ram Offset 0x184ba0790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: param
			Type: Steamworks.GetAuthSessionTicketResponse_t
			Default Value: 
	Method: OnGameRichPresenceJoinRequested:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B9F720
		Ram Offset 0x184ba0320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: param
			Type: Steamworks.GameRichPresenceJoinRequested_t
			Default Value: 
	Method: TryGetInitResult:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04BA38A0
		Ram Offset 0x184ba44a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: initState
			Type: ProjectM.Auth.PlatformInitState
			Default Value: 
	Method: GetEncryptedAppTicket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9EB10
		Ram Offset 0x184b9f710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: System.Action`2<System.Byte[], ProjectM.Auth.SteamPlatformSystem/PlatformError>
			Default Value: 
	Method: GetAuthSessionTicket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9E840
		Ram Offset 0x184b9f440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onGetAuthSessionTicketResponse
			Type: System.Action`4<System.Boolean, Steamworks.EResult, System.Byte[], Steamworks.CSteamID>
			Default Value: 
	Method: BeginAuthSession:
		Accessibility: Public
		Return Type: Steamworks.EBeginAuthSessionResult
		File Offset 0x04B9D880
		Ram Offset 0x184b9e480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pAuthTicket
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: size
			Type: System.UInt16
			Default Value: 
		Parameter 2:
			Name: platformId
			Type: System.UInt64
			Default Value: 
	Method: OnValidateAuthTicketResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BA1610
		Ram Offset 0x184ba2210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: param
			Type: Steamworks.ValidateAuthTicketResponse_t
			Default Value: 
	Method: GetAuthSessionResponseEnum:
		Accessibility: Private
		Return Type: ProjectM.Auth.AuthSessionResponseEnum
		File Offset 0x04B9E700
		Ram Offset 0x184b9f300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eAuthSessionResponse
			Type: Steamworks.EAuthSessionResponse
			Default Value: 
	Method: CheckLicenseSetFlag:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B9DBF0
		Ram Offset 0x184b9e7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userContent
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
		Parameter 1:
			Name: userSteamID
			Type: Steamworks.CSteamID
			Default Value: 
		Parameter 2:
			Name: appId
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: userContentFlag
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
	Method: OnSteamServersConnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BA1470
		Ram Offset 0x184ba2070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: param
			Type: Steamworks.SteamServersConnected_t
			Default Value: 
	Method: OnSteamServersConnectFailure:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BA13D0
		Ram Offset 0x184ba1fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pConnectFailure
			Type: Steamworks.SteamServerConnectFailure_t
			Default Value: 
	Method: OnSteamServersDisconnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BA1510
		Ram Offset 0x184ba2110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pLoggedOff
			Type: Steamworks.SteamServersDisconnected_t
			Default Value: 
	Method: OnPolicyResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BA0000
		Ram Offset 0x184ba0c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: param
			Type: Steamworks.GSPolicyResponse_t
			Default Value: 
	Method: UpdateUser:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04BA4ED0
		Ram Offset 0x184ba5ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: score
			Type: System.UInt32
			Default Value: 
	Method: SetServerData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA3130
		Ram Offset 0x184ba3d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverInitializeData
			Type: ProjectM.ServerBootstrapSystem/MatchmakingServerData
			Default Value: 
		Parameter 1:
			Name: init
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: isDedicated
			Type: System.Boolean
			Default Value: 
	Method: SetServerGameSettingsHash:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BA35F0
		Ram Offset 0x184ba41f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.ServerGameSettings
			Default Value: 
	Method: SetServerSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA3660
		Ram Offset 0x184ba4260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 
	Method: SetServerDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA34C0
		Ram Offset 0x184ba40c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: description
			Type: System.String
			Default Value: 
	Method: DebugStartHeartbeat:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9DC20
		Ram Offset 0x184b9e820
		Virtual Method Slot: 65535

	Method: CancelAuthTicket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9D990
		Ram Offset 0x184b9e590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: authTicket
			Type: System.UInt32
			Default Value: 
	Method: EndAuthSession:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9DFF0
		Ram Offset 0x184b9ebf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.UInt64
			Default Value: 
	Method: TryGetPersonaName:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04BA38B0
		Ram Offset 0x184ba44b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: TryGetPlatformId:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04BA3900
		Ram Offset 0x184ba4500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.UInt64
			Default Value: 
	Method: RequestInternetServerList:
		Accessibility: Public
		Return Type: Steamworks.HServerListRequest
		File Offset 0x04BA2920
		Ram Offset 0x184ba3520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: ProjectM.Auth.SteamPlatformSystem/RequestServerListOptions
			Default Value: 
		Parameter 1:
			Name: onServerResponse
			Type: System.Action`1<ProjectM.Auth.ServerListEntryData>
			Default Value: 
		Parameter 2:
			Name: onRefreshComplete
			Type: System.Action`1<Steamworks.EMatchMakingServerResponse>
			Default Value: 
	Method: RequestLANServerList:
		Accessibility: Public
		Return Type: Steamworks.HServerListRequest
		File Offset 0x04BA2F70
		Ram Offset 0x184ba3b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onServerResponse
			Type: System.Action`1<ProjectM.Auth.ServerListEntryData>
			Default Value: 
		Parameter 1:
			Name: onRefreshComplete
			Type: System.Action`1<Steamworks.EMatchMakingServerResponse>
			Default Value: 
	Method: CancelServerListRequest:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9DAB0
		Ram Offset 0x184b9e6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hServerListRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: IsRefreshing:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B9F3A0
		Ram Offset 0x184b9ffa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hServerListRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: GetFriendSessions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9F0D0
		Ram Offset 0x184b9fcd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: output
			Type: System.Collections.Generic.List`1<ProjectM.Auth.FriendSession>
			Default Value: 
	Method: GetFriendServers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9EC30
		Ram Offset 0x184b9f830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onPingComplete
			Type: System.Action`1<ProjectM.Auth.ServerListEntryData>
			Default Value: 
	Method: ParseCommandLine:
		Accessibility: Public
		Return Type: ProjectM.Auth.SteamPlatformSystem/CommandLineData
		File Offset 0x04BA1DC0
		Ram Offset 0x184ba29c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandLine
			Type: System.String
			Default Value: 
	Method: CancelExistingPing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B9DA40
		Ram Offset 0x184b9e640
		Virtual Method Slot: 65535

	Method: PingServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA27E0
		Ram Offset 0x184ba33e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ip
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: port
			Type: System.UInt16
			Default Value: 
		Parameter 2:
			Name: onPingComplete
			Type: System.Action`1<ProjectM.Auth.ServerListEntryData>
			Default Value: 
	Method: GameServerItemToListEntryData:
		Accessibility: Private
		Return Type: ProjectM.Auth.ServerListEntryData
		File Offset 0x04B9E180
		Ram Offset 0x184b9ed80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: server
			Type: Steamworks.gameserveritem_t
			Default Value: 
	Method: OnServerResponded:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA0AA0
		Ram Offset 0x184ba16a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
		Parameter 1:
			Name: iServer
			Type: System.Int32
			Default Value: 
	Method: GameModeFromTags:
		Accessibility: Private
		Return Type: ProjectM.GameModeType
		File Offset 0x04B9E0F0
		Ram Offset 0x184b9ecf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tags
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: ServerActivityLevelFromTags:
		Accessibility: Private
		Return Type: ProjectM.Network.ServerActivityLevel
		File Offset 0x04BA30A0
		Ram Offset 0x184ba3ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tags
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: OnServerFailedToRespond:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BA06A0
		Ram Offset 0x184ba12a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
		Parameter 1:
			Name: iServer
			Type: System.Int32
			Default Value: 
	Method: OnRefreshComplete:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BA0260
		Ram Offset 0x184ba0e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
		Parameter 1:
			Name: response
			Type: Steamworks.EMatchMakingServerResponse
			Default Value: 
	Method: GetServerRules:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9F2C0
		Ram Offset 0x184b9fec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ip
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: port
			Type: System.UInt16
			Default Value: 
		Parameter 2:
			Name: onRulesResponded
			Type: System.Action`2<System.String, System.String>
			Default Value: 
		Parameter 3:
			Name: onRulesFailedToRespond
			Type: System.Action
			Default Value: 
		Parameter 4:
			Name: onRulesRefreshComplete
			Type: System.Action
			Default Value: 
	Method: CancelServerRules:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9DB30
		Ram Offset 0x184b9e730
		Virtual Method Slot: 65535

	Method: OnServerResponded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: server
			Type: Steamworks.gameserveritem_t
			Default Value: 
	Method: OnServerFailedToRespond:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: OnAddPlayerToList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pchName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: nScore
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: flTimePlayed
			Type: System.Single
			Default Value: 
	Method: OnPlayersFailedToRespond:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: OnPlayersRefreshComplete:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: OnRulesRefreshComplete:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BA0600
		Ram Offset 0x184ba1200
		Virtual Method Slot: 65535

	Method: OnRulesResponded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BA0630
		Ram Offset 0x184ba1230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pchRule
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: pchValue
			Type: System.String
			Default Value: 
	Method: OnRulesFailedToRespond:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BA05D0
		Ram Offset 0x184ba11d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA4EF0
		Ram Offset 0x184ba5af0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
