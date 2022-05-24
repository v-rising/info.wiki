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
		File Offset 0x02C121B0
		Ram Offset 0x182c133b0
		Virtual Method Slot: 65535

	Method: get_AuthSessionTicket:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: get_ServerReady:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02C121A0
		Ram Offset 0x182c133a0
		Virtual Method Slot: 65535

	Method: add_OnAuthSessionResponse:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C12030
		Ram Offset 0x182c13230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate
			Default Value: 
	Method: remove_OnAuthSessionResponse:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C121C0
		Ram Offset 0x182c133c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate
			Default Value: 
	Method: add_OnNewLaunchParamsReceived:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C120D0
		Ram Offset 0x182c132d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate
			Default Value: 
	Method: remove_OnNewLaunchParamsReceived:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C12260
		Ram Offset 0x182c13460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate
			Default Value: 
	Method: get_LogHeader:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x02C12170
		Ram Offset 0x182c13370
		Virtual Method Slot: 65535

	Method: GetSystem:
		Accessibility: Public
		Return Type: ProjectM.Auth.SteamPlatformSystem
		File Offset 0x02C0C230
		Ram Offset 0x182c0d430
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C0C300
		Ram Offset 0x182c0d500
		Virtual Method Slot: 5

	Method: TryInitSocketNetworking:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02C11DE0
		Ram Offset 0x182c12fe0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C0C530
		Ram Offset 0x182c0d730
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 6

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C0E490
		Ram Offset 0x182c0f690
		Virtual Method Slot: 13

	Method: TryInitServer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02C116D0
		Ram Offset 0x182c128d0
		Virtual Method Slot: 65535

	Method: TryInitClient:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02C10970
		Ram Offset 0x182c11b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: initState
			Type: ProjectM.Auth.PlatformInitState
			Default Value: 
	Method: OnPingFailedResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C0CC30
		Ram Offset 0x182c0de30
		Virtual Method Slot: 65535

	Method: OnPingResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C0CD20
		Ram Offset 0x182c0df20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: server
			Type: Steamworks.gameserveritem_t
			Default Value: 
	Method: GetNotificationPosition:
		Accessibility: Private
		Return Type: Steamworks.ENotificationPosition
		File Offset 0x02C0C140
		Ram Offset 0x182c0d340
		Virtual Method Slot: 65535

	Method: OnGetAuthSessionTicketResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C0CA70
		Ram Offset 0x182c0dc70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: param
			Type: Steamworks.GetAuthSessionTicketResponse_t
			Default Value: 
	Method: OnGameRichPresenceJoinRequested:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C0C600
		Ram Offset 0x182c0d800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: param
			Type: Steamworks.GameRichPresenceJoinRequested_t
			Default Value: 
	Method: TryGetInitResult:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02C108F0
		Ram Offset 0x182c11af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: initState
			Type: ProjectM.Auth.PlatformInitState
			Default Value: 
	Method: GetEncryptedAppTicket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C0B9F0
		Ram Offset 0x182c0cbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: System.Action`2<System.Byte[], ProjectM.Auth.SteamPlatformSystem/PlatformError>
			Default Value: 
	Method: GetAuthSessionTicket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C0B720
		Ram Offset 0x182c0c920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onGetAuthSessionTicketResponse
			Type: System.Action`4<System.Boolean, Steamworks.EResult, System.Byte[], Steamworks.CSteamID>
			Default Value: 
	Method: BeginAuthSession:
		Accessibility: Public
		Return Type: Steamworks.EBeginAuthSessionResult
		File Offset 0x02C0A760
		Ram Offset 0x182c0b960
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
		File Offset 0x02C0E4F0
		Ram Offset 0x182c0f6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: param
			Type: Steamworks.ValidateAuthTicketResponse_t
			Default Value: 
	Method: GetAuthSessionResponseEnum:
		Accessibility: Private
		Return Type: ProjectM.Auth.AuthSessionResponseEnum
		File Offset 0x02C0B5E0
		Ram Offset 0x182c0c7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eAuthSessionResponse
			Type: Steamworks.EAuthSessionResponse
			Default Value: 
	Method: CheckLicenseSetFlag:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C0AAD0
		Ram Offset 0x182c0bcd0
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
		File Offset 0x02C0E350
		Ram Offset 0x182c0f550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: param
			Type: Steamworks.SteamServersConnected_t
			Default Value: 
	Method: OnSteamServersConnectFailure:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C0E2B0
		Ram Offset 0x182c0f4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pConnectFailure
			Type: Steamworks.SteamServerConnectFailure_t
			Default Value: 
	Method: OnSteamServersDisconnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C0E3F0
		Ram Offset 0x182c0f5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pLoggedOff
			Type: Steamworks.SteamServersDisconnected_t
			Default Value: 
	Method: OnPolicyResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C0CEE0
		Ram Offset 0x182c0e0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: param
			Type: Steamworks.GSPolicyResponse_t
			Default Value: 
	Method: UpdateUser:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02C11F20
		Ram Offset 0x182c13120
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
		File Offset 0x02C10130
		Ram Offset 0x182c11330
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
		File Offset 0x02C10640
		Ram Offset 0x182c11840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.ServerGameSettings
			Default Value: 
	Method: SetServerSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C106B0
		Ram Offset 0x182c118b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 
	Method: SetServerDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C10510
		Ram Offset 0x182c11710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: description
			Type: System.String
			Default Value: 
	Method: DebugStartHeartbeat:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C0AB00
		Ram Offset 0x182c0bd00
		Virtual Method Slot: 65535

	Method: CancelAuthTicket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C0A870
		Ram Offset 0x182c0ba70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: authTicket
			Type: System.UInt32
			Default Value: 
	Method: EndAuthSession:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C0AED0
		Ram Offset 0x182c0c0d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.UInt64
			Default Value: 
	Method: TryGetPersonaName:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02C10900
		Ram Offset 0x182c11b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: TryGetPlatformId:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02C10950
		Ram Offset 0x182c11b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.UInt64
			Default Value: 
	Method: RequestInternetServerList:
		Accessibility: Public
		Return Type: Steamworks.HServerListRequest
		File Offset 0x02C0F800
		Ram Offset 0x182c10a00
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
		Parameter 3:
			Name: initialRefresh
			Type: System.Boolean
			Default Value: False
	Method: RequestLANServerList:
		Accessibility: Public
		Return Type: Steamworks.HServerListRequest
		File Offset 0x02C0FF70
		Ram Offset 0x182c11170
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
		File Offset 0x02C0A990
		Ram Offset 0x182c0bb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hServerListRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: IsRefreshing:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02C0C280
		Ram Offset 0x182c0d480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hServerListRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: GetFriendSessions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C0BFB0
		Ram Offset 0x182c0d1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: output
			Type: System.Collections.Generic.List`1<ProjectM.Auth.FriendSession>
			Default Value: 
	Method: GetFriendServers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C0BB10
		Ram Offset 0x182c0cd10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onPingComplete
			Type: System.Action`1<ProjectM.Auth.ServerListEntryData>
			Default Value: 
	Method: ParseCommandLine:
		Accessibility: Public
		Return Type: ProjectM.Auth.SteamPlatformSystem/CommandLineData
		File Offset 0x02C0ECA0
		Ram Offset 0x182c0fea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandLine
			Type: System.String
			Default Value: 
	Method: CancelExistingPing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C0A920
		Ram Offset 0x182c0bb20
		Virtual Method Slot: 65535

	Method: PingServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C0F6C0
		Ram Offset 0x182c108c0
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
		File Offset 0x02C0B060
		Ram Offset 0x182c0c260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: server
			Type: Steamworks.gameserveritem_t
			Default Value: 
	Method: OnServerResponded:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C0D980
		Ram Offset 0x182c0eb80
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
		File Offset 0x02C0AFD0
		Ram Offset 0x182c0c1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tags
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: ServerActivityLevelFromTags:
		Accessibility: Private
		Return Type: ProjectM.Network.ServerActivityLevel
		File Offset 0x02C100A0
		Ram Offset 0x182c112a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tags
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: OnServerFailedToRespond:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C0D580
		Ram Offset 0x182c0e780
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
		File Offset 0x02C0D140
		Ram Offset 0x182c0e340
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
		File Offset 0x02C0C1A0
		Ram Offset 0x182c0d3a0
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
		File Offset 0x02C0AA10
		Ram Offset 0x182c0bc10
		Virtual Method Slot: 65535

	Method: OnServerResponded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: server
			Type: Steamworks.gameserveritem_t
			Default Value: 
	Method: OnServerFailedToRespond:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: OnAddPlayerToList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: OnPlayersRefreshComplete:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: OnRulesRefreshComplete:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C0D4E0
		Ram Offset 0x182c0e6e0
		Virtual Method Slot: 65535

	Method: OnRulesResponded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C0D510
		Ram Offset 0x182c0e710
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
		File Offset 0x02C0D4B0
		Ram Offset 0x182c0e6b0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C11F40
		Ram Offset 0x182c13140
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
