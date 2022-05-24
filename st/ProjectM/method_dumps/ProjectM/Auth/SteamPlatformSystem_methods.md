Type: SteamPlatformSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.UInt64 get_UserID()
		Steamworks.CSteamID _UserID = this._UserID
		return _UserID



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Byte[] get_AuthSessionTicket()
		System.Byte[] _AuthSessionTicket = this._AuthSessionTicket
		return _AuthSessionTicket



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Boolean get_ServerReady()

		if (this._ServerInitSuccess == False)
		    ulong local1 = 0
		    return local1
		endif
        
		System.Boolean _ServerPolicyResponse = this._ServerPolicyResponse
		return _ServerPolicyResponse



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void add_OnAuthSessionResponse(ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate value)

		System.Delegate delegate = System.Delegate.Combine()

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184BA5C73
            endif
		endif
        

		if (delegate == this)
		    return

		    INSN_184BA5C73:



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void remove_OnAuthSessionResponse(ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate value)

		System.Delegate delegate = System.Delegate.Remove()

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184BA5DF3
            endif
		endif
        

		if (delegate == this)
		    return

		    INSN_184BA5DF3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void add_OnNewLaunchParamsReceived(ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate value)

		System.Delegate delegate = System.Delegate.Combine()

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184BA5D13
            endif
		endif
        

		if (delegate == this)
		    return

		    INSN_184BA5D13:



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void remove_OnNewLaunchParamsReceived(ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate value)

		System.Delegate delegate = System.Delegate.Remove()

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184BA5E93
            endif
		endif
        

		if (delegate == this)
		    return

		    INSN_184BA5E93:



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.String get_LogHeader()

		if (constant1 == 0)
		endif
        
		return "SteamPlatformSystem -"



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	static ProjectM.Auth.SteamPlatformSystem GetSystem()
		ulong local0 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		if (defaultWorld != 0)

		    ProjectM.Auth.SteamPlatformSystem existingSystem = defaultWorld.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()
		    return existingSystem
		endif
        
		return defaultWorld



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnCreate()

		if (constant5 == 0)
		endif
        

		System.String string = System.String.Concat("SteamPlatformSystem -", " Entering OnCreate!") //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local4 = 0

		System.Boolean isBatchMode = UnityEngine.Application.isBatchMode
		ulong local6 = 0

		System.Boolean isBatchMode2 = UnityEngine.Application.isBatchMode
		this._IsServer = isBatchMode2
		System.Boolean local8 = isBatchMode == False
		this._IsClient = local8

		if (isBatchMode != False)
            goto INSN_184BA00EB
        endif

		System.Boolean boolean = this.TryInitClient()
		this._ClientInitSuccess = boolean
		System.Boolean _IsServer = this._IsServer

		INSN_184BA00EB:

		if (_IsServer == False)
            goto INSN_184BA00FC
        endif

		System.Boolean boolean2 = this.TryInitServer()
		this._ServerInitSuccess = boolean2

		INSN_184BA00FC:
		System.Boolean _IsClient = this._IsClient

		if (_IsClient != False)
            goto INSN_184BA010D
        endif

		if (this._IsServer == _IsClient)
            goto INSN_184BA023A
        endif

		INSN_184BA010D:
		System.Boolean _IsClient2 = this._IsClient
		ulong local16 = 0
		  = .

		if (this._IsServer == local16)
            goto INSN_184BA0165
        endif
		System.Boolean _ServerInitSuccess = this._ServerInitSuccess

		INSN_184BA0165:
		System.Boolean local19 = _ServerInitSuccess != False

		if (_IsClient2 == False)
            goto INSN_184BA0177
        endif
		System.Boolean _ClientInitSuccess = this._ClientInitSuccess

		INSN_184BA0177:
		System.Boolean local22 = _ClientInitSuccess != False
		ulong local23 = 0

		[instruction error - managed method being called is null]

		Stunlock.Network.Steam.Wrapper.SteamSocketNetworking.BeginInitialize()

		System.Boolean boolean3 = Stunlock.Network.Steam.Wrapper.SteamSocketNetworking.HasInitializeFinished(local16) //(Boolean& initializeSuccess)

		if (boolean3 != False)
            goto INSN_184BA022A
        endif

		Stunlock.Network.Steam.Wrapper.SteamSocketNetworking.Update(True, True) //(Boolean runSteamworksCallbacks, Boolean updateNetConnections)
		System.Int32 1 = 1

		System.Threading.Thread.Sleep(1) //(Int32 millisecondsTimeout)

		System.Boolean boolean4 = Stunlock.Network.Steam.Wrapper.SteamSocketNetworking.HasInitializeFinished(local16) //(Boolean& initializeSuccess)

		if (boolean4 == False)
            goto INSN_184BA0200
        endif

		INSN_184BA022A:

		System.Boolean useAnyAPI = .UseAnyAPI
		this._NetworkingInitSuccess = True

		INSN_184BA023A:
		this._InitDone = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Boolean TryInitSocketNetworking()
		ulong local1 = 0
		  = .

		if (this._IsServer != local1)
		endif
        
		System.Boolean local4 = local1 != 0

		if (this._IsClient == local1)
            goto INSN_184BA59FC
        endif
		System.Boolean _ClientInitSuccess = this._ClientInitSuccess

		INSN_184BA59FC:
		System.Boolean local7 = _ClientInitSuccess != False
		ulong local8 = 0

		[instruction error - managed method being called is null]

		Stunlock.Network.Steam.Wrapper.SteamSocketNetworking.BeginInitialize()

		System.Boolean boolean = Stunlock.Network.Steam.Wrapper.SteamSocketNetworking.HasInitializeFinished(local1) //(Boolean& initializeSuccess)

		if (boolean != False)
            goto INSN_184BA5AAA
        endif

		Stunlock.Network.Steam.Wrapper.SteamSocketNetworking.Update(True, True) //(Boolean runSteamworksCallbacks, Boolean updateNetConnections)
		System.Int32 1 = 1

		System.Threading.Thread.Sleep(1) //(Int32 millisecondsTimeout)

		System.Boolean boolean2 = Stunlock.Network.Steam.Wrapper.SteamSocketNetworking.HasInitializeFinished(local1) //(Boolean& initializeSuccess)

		if (boolean2 == False)
            goto INSN_184BA5A80
        endif

		INSN_184BA5AAA:

		System.Boolean useAnyAPI = .UseAnyAPI
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnDestroy()
		  = .

		if ( != 0)

		    .Shutdown()
		endif
        
		ProjectM.Auth.EOSPlatform _EOS = this._EOS

		if (_EOS == 0)
            goto INSN_184BA02C4
        endif

		_EOS.Destroy()

		INSN_184BA02C4:
		ulong local5 = 0

		Stunlock.Network.Steam.Wrapper.SteamSocketNetworkingLogs.Shutdown()
		ulong local6 = 0

		Stunlock.Network.Steam.Wrapper.SteamSocketNetworking.Shutdown()

		if (this._IsClient == False)
            goto INSN_184BA02E5
        endif

		if (this._ClientInitSuccess == False)
            goto INSN_184BA02E5
        endif
		ulong local7 = 0

		Steamworks.SteamAPI.Shutdown()

		INSN_184BA02E5:

		if (this._IsServer == False)
            goto INSN_184BA030D
        endif

		if (this._ServerInitSuccess == False)
            goto INSN_184BA030D
        endif
		ulong local9 = 0

		Steamworks.SteamGameServer.SetAdvertiseServerActive(local9) //(Boolean bActive)
		ulong local10 = 0

		Steamworks.SteamGameServer.LogOff()
		ulong local11 = 0

		Steamworks.GameServer.Shutdown()
		return

		INSN_184BA030D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnStartRunning()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnUpdate()

		if (this._IsClient != False)

		    if (this._ClientInitSuccess != False)
		        ulong local1 = 0

		        Steamworks.SteamAPI.RunCallbacks()
		    endif
            

		    if (this._IsServer == False)
                goto INSN_184BA21DF
            endif

		    if (this._ServerInitSuccess == False)
                goto INSN_184BA21DF
            endif
		    ulong local2 = 0

		    Steamworks.GameServer.RunCallbacks()

		    INSN_184BA21DF:
		    ulong local4 = 0

		    Stunlock.Network.Steam.Wrapper.SteamSocketNetworking.Update(local4, True) //(Boolean runSteamworksCallbacks, Boolean updateNetConnections)
		    ProjectM.Auth.EOSPlatform _EOS = this._EOS

		    if (_EOS == 0)
                goto INSN_184BA2203
            endif

		    _EOS.Update()
		    return

		    INSN_184BA2203:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Boolean TryInitServer()
		ulong local1 = 0
		ulong local2 = 0

		ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings
		ulong local4 = 0

		System.String[] commandLineArgs = System.Environment.GetCommandLineArgs()
		ulong local6 = 0

		System.Boolean boolean = ProjectM.Shared.CommandLineUtils.TryGetParameterUShort(commandLineArgs, "-gamePort", local1, local6) //(String[] commandLineArgs, String parameterName, UInt16& parameterValue, UInt16 defaultValue)

		if (boolean != False)

		    if (constant38 == local1)
		    endif
            

		    System.String string = System.String.Format("{0} CommandLine GamePort: {1}", "SteamPlatformSystem -", local9) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.Log(string) //(Object message)
		endif
        
		System.Int32 queryPort = serverHostSettings.QueryPort
		ulong local15 = 0

		System.Boolean boolean2 = ProjectM.Shared.CommandLineUtils.TryGetParameterUShort(commandLineArgs, "-queryPort", local1, local15) //(String[] commandLineArgs, String parameterName, UInt16& parameterValue, UInt16 defaultValue)

		if (boolean2 == False)
            goto INSN_184BA55C4
        endif

		if (constant52 != local1)
            goto INSN_184BA5567
        endif

		INSN_184BA5567:

		System.String string2 = System.String.Format("{0} CommandLine QueryPort: {1}", "SteamPlatformSystem -", local17) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string2) //(Object message)

		INSN_184BA55C4:
		System.Boolean local21 = serverHostSettings.Secure != local1
		ulong local23 = 0

		System.Boolean boolean3 = Steamworks.GameServer.Init()

		if (boolean3 == False)
            goto INSN_184BA5918
        endif
		ulong local25 = 0

		Steamworks.SteamGameServerNetworkingUtils.InitRelayNetworkAccess()
		ulong local26 = 0

		System.Boolean initialized = Stunlock.Network.Steam.Wrapper.SteamSocketNetworkingLogs.Initialized

		if (initialized != False)
            goto INSN_184BA5625
        endif
		System.Int64 local29 = 1
		System.Int32 5 = 5

		Stunlock.Network.Steam.Wrapper.SteamSocketNetworkingLogs.InitializeLogging(5, local29, local29) //(ESteamNetworkingSocketsDebugOutputType logLevel, Boolean captureSteamAPILogs, Boolean captureSteamNetworkingLogs)

		INSN_184BA5625:
		System.Int32 1 = 1

		System.Boolean boolean4 = Steamworks.SteamGameServerNetworkingSockets.BeginAsyncRequestFakeIP(1) //(Int32 nNumPorts)
		ulong local32 = 0

		Steamworks.SteamGameServer.LogOnAnonymous()

		if (constant71 != local1)
            goto INSN_184BA5665
        endif

		INSN_184BA5665:

		System.String string3 = System.String.Concat("SteamPlatformSystem -", "  Setting Product and Modir: V Rising") //(String str0, String str1)

		UnityEngine.Debug.Log(string3) //(Object message)

		Steamworks.SteamGameServer.SetProduct("V Rising") //(String pszProduct)

		Steamworks.SteamGameServer.SetModDir("V Rising") //(String pszModDir)
		ulong local39 = 0

		Steamworks.SteamGameServer.SetAdvertiseServerActive(local39) //(Boolean bActive)
		ulong local40 = 0

		Steamworks.AppId_t appID = Steamworks.SteamGameServerUtils.GetAppID()
		System.UInt32 local42 = appID.m_AppId

		if (constant81 != local1)
            goto INSN_184BA56F0
        endif

		INSN_184BA56F0:

		System.String string4 = System.String.Format("{0}  Server App ID: {1}", "SteamPlatformSystem -", "SteamPlatformSystem -") //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string4) //(Object message)
		Steamworks.AppId_t aPP_ID = this.APP_ID
		System.UInt32 local48 = aPP_ID.m_AppId

		System.Boolean boolean5 = Steamworks.AppId_t.op_Inequality()

		if (boolean5 != False)
            goto INSN_184BA58F3
        endif
		Steamworks.Callback`1/DispatchDelegate<Steamworks.ValidateAuthTicketResponse_t> dispatchDelegate = new Steamworks.Callback`1/DispatchDelegate<Steamworks.ValidateAuthTicketResponse_t>()

		dispatchDelegate..ctor(this, {'OnValidateAuthTicketResponse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Steamworks.Callback`1<Steamworks.ValidateAuthTicketResponse_t> callback = Steamworks.Callback`1.CreateGameServer(dispatchDelegate) //(DispatchDelegate func)
		this._ValidateAuthTicketResponse = callback
		Steamworks.Callback`1/DispatchDelegate<Steamworks.SteamServersConnected_t> dispatchDelegate2 = new Steamworks.Callback`1/DispatchDelegate<Steamworks.SteamServersConnected_t>()

		dispatchDelegate2..ctor(this, {'OnSteamServersConnected' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Steamworks.Callback`1<Steamworks.SteamServersConnected_t> callback2 = Steamworks.Callback`1.CreateGameServer(dispatchDelegate2) //(DispatchDelegate func)
		this._CallbackSteamServersConnected = callback2
		Steamworks.Callback`1/DispatchDelegate<Steamworks.SteamServersDisconnected_t> dispatchDelegate3 = new Steamworks.Callback`1/DispatchDelegate<Steamworks.SteamServersDisconnected_t>()

		dispatchDelegate3..ctor(this, {'OnSteamServersDisconnected' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Steamworks.Callback`1<Steamworks.SteamServersDisconnected_t> callback3 = Steamworks.Callback`1.CreateGameServer(dispatchDelegate3) //(DispatchDelegate func)
		this._CallbackSteamServersDisconnected = callback3
		Steamworks.Callback`1/DispatchDelegate<Steamworks.GSPolicyResponse_t> dispatchDelegate4 = new Steamworks.Callback`1/DispatchDelegate<Steamworks.GSPolicyResponse_t>()

		dispatchDelegate4..ctor(this, {'OnPolicyResponse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Steamworks.Callback`1<Steamworks.GSPolicyResponse_t> callback4 = Steamworks.Callback`1.CreateGameServer(dispatchDelegate4) //(DispatchDelegate func)
		this._CallbackPolicyResponse = callback4

		if (constant112 != local1)
            goto INSN_184BA589B
        endif

		INSN_184BA589B:

		System.String string5 = System.String.Concat("SteamPlatformSystem -", " Steam GameServer Initialized!") //(String str0, String str1)

		UnityEngine.Debug.Log(string5) //(Object message)
		System.Int64 local61 = 1
		return local61

		INSN_184BA58F3:

		if (constant122 != local1)
            goto INSN_184BA590F
        endif

		INSN_184BA590F:

		INSN_184BA5918:

		if (constant125 != local1)
            goto INSN_184BA5934
        endif

		INSN_184BA5934:

		System.String string6 = System.String.Concat("SteamPlatformSystem -", " Unable to Initialize Steam GameServer!") //(String str0, String str1)

		UnityEngine.Debug.LogError(string6) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Boolean TryInitClient(ProjectM.Auth.PlatformInitState& initState)
		System.Int64 local3 = 1024
		System.Byte[] local4 = new System.Byte[1024]
		this._AuthSessionTicket = local4
		System.Int64 local5 = 0x8000
		System.Byte[] local6 = new System.Byte[32768]
		this._AppTicketDownloadBuffer = local6
		ulong local7 = 0

		[instruction error - managed method being called is null]

		if (local6 != 0)
		    ulong local8 = 0

		    System.Boolean boolean = Steamworks.SteamAPI.Init()

		    if (boolean != False)
		        System.Int64 local11 = 1
		        System.Int32 5 = 5

		        Stunlock.Network.Steam.Wrapper.SteamSocketNetworkingLogs.InitializeLogging(5, local11, local11) //(ESteamNetworkingSocketsDebugOutputType logLevel, Boolean captureSteamAPILogs, Boolean captureSteamNetworkingLogs)
		        ulong local12 = 0

		        Steamworks.SteamNetworkingUtils.InitRelayNetworkAccess()

		        if (constant57 == 0)
		        endif
                

		        System.String string = System.String.Concat("SteamPlatformSystem -", " Steamworks API initialization Succeeded!") //(String str0, String str1)

		        UnityEngine.Debug.Log(string) //(Object message)
		        Steamworks.Callback`1/DispatchDelegate<Steamworks.GetAuthSessionTicketResponse_t> dispatchDelegate = new Steamworks.Callback`1/DispatchDelegate<Steamworks.GetAuthSessionTicketResponse_t>()

		        dispatchDelegate..ctor(this, {'OnGetAuthSessionTicketResponse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        Steamworks.Callback`1<Steamworks.GetAuthSessionTicketResponse_t> callback = Steamworks.Callback`1.Create(dispatchDelegate) //(DispatchDelegate func)
		        this._GetAuthSessionTicketResponse = callback
		        ulong local18 = 0

		        Steamworks.CallResult`1<T> callResult = Steamworks.CallResult`1.Create(local18) //(APIDispatchDelegate func)
		        this._OnEncryptedAppTicketResponseCallResult = callResult
		        Steamworks.ISteamMatchmakingServerListResponse/ServerResponded serverResponded = new Steamworks.ISteamMatchmakingServerListResponse/ServerResponded()

		        serverResponded..ctor(this, {'OnServerResponded' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        Steamworks.ISteamMatchmakingServerListResponse/ServerFailedToRespond serverFailedToRespond = new Steamworks.ISteamMatchmakingServerListResponse/ServerFailedToRespond()

		        serverFailedToRespond..ctor(this, {'OnServerFailedToRespond' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        Steamworks.ISteamMatchmakingServerListResponse/RefreshComplete refreshComplete = new Steamworks.ISteamMatchmakingServerListResponse/RefreshComplete()

		        refreshComplete..ctor(this, {'OnRefreshComplete' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        Steamworks.ISteamMatchmakingServerListResponse iSteamMatchmakingServerListResponse = new Steamworks.ISteamMatchmakingServerListResponse()
		        ulong local27 = 0

		        iSteamMatchmakingServerListResponse..ctor(serverResponded, serverFailedToRespond, refreshComplete) //(ServerResponded onServerResponded, ServerFailedToRespond onServerFailedToRespond, RefreshComplete onRefreshComplete)
		        this._ServerListResponse = iSteamMatchmakingServerListResponse
		        Steamworks.ISteamMatchmakingPingResponse/ServerResponded serverResponded2 = new Steamworks.ISteamMatchmakingPingResponse/ServerResponded()

		        serverResponded2..ctor(this, {'OnPingResponse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        Steamworks.ISteamMatchmakingPingResponse/ServerFailedToRespond serverFailedToRespond2 = new Steamworks.ISteamMatchmakingPingResponse/ServerFailedToRespond()

		        serverFailedToRespond2..ctor(this, {'OnPingFailedResponse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        Steamworks.ISteamMatchmakingPingResponse iSteamMatchmakingPingResponse = new Steamworks.ISteamMatchmakingPingResponse()

		        iSteamMatchmakingPingResponse..ctor(serverResponded2, serverFailedToRespond2) //(ServerResponded onServerResponded, ServerFailedToRespond onServerFailedToRespond)
		        this._PingResponse = iSteamMatchmakingPingResponse
		        Steamworks.ISteamMatchmakingPlayersResponse/AddPlayerToList addPlayerToList = new Steamworks.ISteamMatchmakingPlayersResponse/AddPlayerToList()

		        addPlayerToList..ctor(this, {'OnAddPlayerToList' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        Steamworks.ISteamMatchmakingPlayersResponse/PlayersFailedToRespond playersFailedToRespond = new Steamworks.ISteamMatchmakingPlayersResponse/PlayersFailedToRespond()

		        playersFailedToRespond..ctor(this, {'OnPlayersFailedToRespond' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        Steamworks.ISteamMatchmakingPlayersResponse/PlayersRefreshComplete playersRefreshComplete = new Steamworks.ISteamMatchmakingPlayersResponse/PlayersRefreshComplete()

		        playersRefreshComplete..ctor(this, {'OnPlayersRefreshComplete' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        Steamworks.ISteamMatchmakingPlayersResponse iSteamMatchmakingPlayersResponse = new Steamworks.ISteamMatchmakingPlayersResponse()

		        iSteamMatchmakingPlayersResponse..ctor(addPlayerToList, playersFailedToRespond, playersRefreshComplete) //(AddPlayerToList onAddPlayerToList, PlayersFailedToRespond onPlayersFailedToRespond, PlayersRefreshComplete onPlayersRefreshComplete)
		        this._PlayersResponse = iSteamMatchmakingPlayersResponse
		        Steamworks.ISteamMatchmakingRulesResponse/RulesResponded rulesResponded = new Steamworks.ISteamMatchmakingRulesResponse/RulesResponded()

		        rulesResponded..ctor(this, {'OnRulesResponded' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        Steamworks.ISteamMatchmakingRulesResponse/RulesFailedToRespond rulesFailedToRespond = new Steamworks.ISteamMatchmakingRulesResponse/RulesFailedToRespond()

		        rulesFailedToRespond..ctor(this, {'OnRulesFailedToRespond' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        Steamworks.ISteamMatchmakingRulesResponse/RulesRefreshComplete rulesRefreshComplete = new Steamworks.ISteamMatchmakingRulesResponse/RulesRefreshComplete()

		        rulesRefreshComplete..ctor(this, {'OnRulesRefreshComplete' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        Steamworks.ISteamMatchmakingRulesResponse iSteamMatchmakingRulesResponse = new Steamworks.ISteamMatchmakingRulesResponse()

		        iSteamMatchmakingRulesResponse..ctor(rulesResponded, rulesFailedToRespond, rulesRefreshComplete) //(RulesResponded onRulesResponded, RulesFailedToRespond onRulesFailedToRespond, RulesRefreshComplete onRulesRefreshComplete)
		        this._RulesResponse = iSteamMatchmakingRulesResponse
		        ulong local48 = 0

		        Steamworks.SteamAPI.RunCallbacks()
		        ulong local49 = 0

		        Steamworks.AppId_t appID = Steamworks.SteamUtils.GetAppID()
		        System.UInt32 local51 = appID.m_AppId
		        this._AppID = appID
		        Steamworks.AppId_t aPP_ID = this.APP_ID
		        System.UInt32 local54 = aPP_ID.m_AppId

		        System.Boolean boolean2 = Steamworks.AppId_t.op_Inequality()

		        if (boolean2 != False)
                    goto INSN_184BA4F30
                endif
		        ulong local56 = 0

		        Steamworks.CSteamID steamID = Steamworks.SteamUser.GetSteamID()
		        this._UserID = steamID
		        ulong local58 = 0

		        System.String personaName = Steamworks.SteamFriends.GetPersonaName()
		        ulong local60 = 0

		        Steamworks.CSteamID appOwner = Steamworks.SteamApps.GetAppOwner()
		        System.Int64 local62 = 5
		        System.Object[] local63 = new System.Object[5]

		        if (constant110 != local27)
                    goto INSN_184BA4BC9
                endif

		        INSN_184BA4BC9:

		        if ("SteamPlatformSystem -" == 0)
                    goto INSN_184BA4BF6
                endif

		        if ("SteamPlatformSystem -" == 0)
                    goto INSN_184BA51C1
                endif

		        INSN_184BA4BF6:
		        local63[0] = "SteamPlatformSystem -"
		        Steamworks.AppId_t _AppID = this._AppID

		        if (_AppID == 0)
                    goto INSN_184BA4C4E
                endif

		        if (_AppID == 0)
                    goto INSN_184BA51E1
                endif

		        INSN_184BA4C4E:
		        local63[1] = _AppID
		        Steamworks.CSteamID _UserID = this._UserID

		        if (_UserID == 0)
                    goto INSN_184BA4CA7
                endif

		        if (_UserID == 0)
                    goto INSN_184BA5201
                endif

		        INSN_184BA4CA7:
		        local63[2] = _UserID

		        if (personaName == 0)
                    goto INSN_184BA4CDD
                endif

		        if (_UserID == 0)
                    goto INSN_184BA5221
                endif

		        INSN_184BA4CDD:
		        local63[3] = personaName

		        if (_UserID == 0)
                    goto INSN_184BA4D2C
                endif

		        if (_UserID == 0)
                    goto INSN_184BA5241
                endif

		        INSN_184BA4D2C:
		        local63[4] = _UserID

		        System.String string2 = System.String.Format("{0} Steam Info - AppID: {1}, UserID: {2}, PersonaName: {3}, AppOwner: {4}", local63) //(String format, Object[] args)

		        UnityEngine.Debug.Log(string2) //(Object message)
		        Steamworks.AppId_t _AppID2 = this._AppID

		        System.Boolean boolean3 = Steamworks.SteamApps.BIsAppInstalled(_AppID2) //(AppId_t appID)
		        System.Int32 64 = 64

		        System.Boolean currentBetaName = Steamworks.SteamApps.GetCurrentBetaName()
		        Steamworks.CSteamID _UserID2 = this._UserID

		        System.Boolean boolean4 = Steamworks.CSteamID.op_Inequality(appOwner, _UserID2) //(CSteamID x, CSteamID y)

		        if (boolean4 != False)
                    goto INSN_184BA4F16
                endif
		        ulong local77 = 0

		        ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		        ProjectM.GeneralSettings general = clientSettings.General
		        ProjectM.NotificationPosition platformNotificationPosition = general.PlatformNotificationPosition

		        if (platformNotificationPosition == 0)
                    goto INSN_184BA4E21
                endif

		        if (platformNotificationPosition == 0)
                    goto INSN_184BA4E1B
                endif

		        if (platformNotificationPosition == 0)
                    goto INSN_184BA4E0B
                endif

		        if (platformNotificationPosition == 1)
                    goto INSN_184BA4E13
                endif

		        INSN_184BA4E0B:

		        INSN_184BA4E13:

		        INSN_184BA4E1B:
		        System.Int64 local83 = 1

		        INSN_184BA4E21:

		        Steamworks.SteamUtils.SetOverlayNotificationPosition()
		        ulong local86 = 0

		        System.Boolean boolean5 = Steamworks.SteamUtils.InitFilterText(local86) //(UInt32 unFilterOptions)

		        if (constant160 != 0)
                    goto INSN_184BA4E53
                endif

		        INSN_184BA4E53:

		        System.String string3 = System.String.Format("{0} Enabling Steam FilterText, Success: {1}", "SteamPlatformSystem -", "SteamPlatformSystem -") //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.Log(string3) //(Object message)
		        Steamworks.Callback`1/DispatchDelegate<Steamworks.GameRichPresenceJoinRequested_t> dispatchDelegate2 = new Steamworks.Callback`1/DispatchDelegate<Steamworks.GameRichPresenceJoinRequested_t>()

		        dispatchDelegate2..ctor(this, {'OnGameRichPresenceJoinRequested' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        Steamworks.Callback`1<Steamworks.GameRichPresenceJoinRequested_t> callback2 = Steamworks.Callback`1.Create(dispatchDelegate2) //(DispatchDelegate func)
		        this._OnGameRichPresenceJoinRequested = callback2
		        System.Int64 local93 = 1
		        return local93

		        INSN_184BA4F16:
		        ulong local94 = 0
		        return local94

		        INSN_184BA4F30:

		        if (constant177 != local83)
                    goto INSN_184BA4F4C
                endif

		        INSN_184BA4F4C:

		        System.String string4 = System.String.Concat("SteamPlatformSystem -", "  App ID missmatch!") //(String str0, String str1)

		        UnityEngine.Debug.LogError(string4) //(Object message)
		    endif
            

		    if (constant185 != 0)
                goto INSN_184BA4FB3
            endif

		    INSN_184BA4FB3:

		    System.String string5 = System.String.Concat("SteamPlatformSystem -", " Steamworks API initialization Failed!") //(String str0, String str1)

		    UnityEngine.Debug.LogWarning(string5) //(Object message)
		endif
        

		if (constant195 != 0)
            goto INSN_184BA501D
        endif

		INSN_184BA501D:

		System.String string6 = System.String.Concat("SteamPlatformSystem -", " Steam is not Running!") //(String str0, String str1)

		UnityEngine.Debug.LogWarning(string6) //(Object message)
		System.Int64 local104 = 3
		initState.value__ = local104

		if (constant205 != 0)
            goto INSN_184BA5089
        endif

		INSN_184BA5089:

		System.String string7 = System.String.Concat("SteamPlatformSystem -", " DllNotFoundException when trying to check if Steam is running!") //(String str0, String str1)

		UnityEngine.Debug.LogError(string7) //(Object message)

		UnityEngine.Debug.LogException()

		if (constant219 != 0)
            goto INSN_184BA5133
        endif

		INSN_184BA5133:

		System.String string8 = System.String.Concat("SteamPlatformSystem -", " Exception when trying to check if Steam is running!") //(String str0, String str1)

		UnityEngine.Debug.LogError(string8) //(Object message)

		UnityEngine.Debug.LogException()

		INSN_184BA51C1:

		INSN_184BA51E1:

		INSN_184BA5201:

		INSN_184BA5221:

		INSN_184BA5241:



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnPingFailedResponse()
		Steamworks.HServerQuery _PingQuery = this._PingQuery

		Steamworks.SteamMatchmakingServers.CancelServerQuery(_PingQuery) //(HServerQuery hServerQuery)
		System.Collections.Generic.Queue`1<ProjectM.Auth.SteamPlatformSystem/PingRequest> _QueuedPingRequests = this._QueuedPingRequests
		Steamworks.HServerQuery invalid = Steamworks.HServerQuery.Invalid
		this._PingQuery = invalid

		if ( > 0)

		    T t = .Dequeue()

		    this.PingServer()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnPingResponse(Steamworks.gameserveritem_t server)
		Steamworks.HServerQuery _PingQuery = this._PingQuery

		Steamworks.SteamMatchmakingServers.CancelServerQuery(_PingQuery) //(HServerQuery hServerQuery)
		System.Action`1<ProjectM.Auth.ServerListEntryData> _OnPingComplete = this._OnPingComplete
		Steamworks.HServerQuery invalid = Steamworks.HServerQuery.Invalid
		this._PingQuery = invalid

		if (_OnPingComplete != 0)

		    ProjectM.Auth.ServerListEntryData serverListEntryData = .GameServerItemToListEntryData()
		    System.String ipAddress = serverListEntryData.IpAddress
		    System.String name = serverListEntryData.Name
		    System.String sessionId = serverListEntryData.SessionId
		    System.String friendsPlaying = serverListEntryData.FriendsPlaying
		    System.Nullable`1<ProjectM.Auth.ServerListExtendedData> extendedData = serverListEntryData.ExtendedData
		    System.Collections.Generic.List`1<System.String> tags = serverListEntryData.Tags
		    System.Int32 clanSize = serverListEntryData.ClanSize
		    System.Single activityWeight = serverListEntryData.DebugData.ActivityWeight

		    _OnPingComplete.Invoke()
		endif
        
		System.Collections.Generic.Queue`1<ProjectM.Auth.SteamPlatformSystem/PingRequest> _QueuedPingRequests = this._QueuedPingRequests

		if ( <= 0)
            goto INSN_184BA0BD7
        endif

		T t = .Dequeue()

		this.PingServer()

		INSN_184BA0BD7:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	Steamworks.ENotificationPosition GetNotificationPosition()
		ulong local1 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GeneralSettings general = clientSettings.General
		ProjectM.NotificationPosition platformNotificationPosition = general.PlatformNotificationPosition

		if (platformNotificationPosition != 0)

		    if (platformNotificationPosition != 0)

		        if (platformNotificationPosition != 0)

		            if (platformNotificationPosition == 1)
		                return clientSettings
		            endif
                    
		            System.Int64 local5 = 2
		            return local5
		        endif
                
		        System.Int64 local6 = 1
		        return local6
		    endif
            
		    ulong local7 = 0
		    return local7
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnGetAuthSessionTicketResponse(Steamworks.GetAuthSessionTicketResponse_t param)

		if (constant9 == 0)
		endif
        

		System.String string = System.String.Format("{0} {1} - Result: {2}", "SteamPlatformSystem -", "OnGetAuthSessionTicketResponse", "OnGetAuthSessionTicketResponse") //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.Log(string) //(Object message)

		if (this._OnGetAuthSessionTicketResponse != 0)
            goto INSN_184BA08F6
        endif

		if (constant23 != 0)
            goto INSN_184BA08B0
        endif

		INSN_184BA08B0:

		System.String string2 = System.String.Concat("SteamPlatformSystem -", " Got AuthSessionTicketResponse but were not expecting one.") //(String str0, String str1)

		UnityEngine.Debug.LogError(string2) //(Object message)

		INSN_184BA08F6:
		System.Action`4<System.Boolean,Steamworks.EResult,System.Byte[],Steamworks.CSteamID> _OnGetAuthSessionTicketResponse = this._OnGetAuthSessionTicketResponse

		if (_OnGetAuthSessionTicketResponse == 0)
            goto INSN_184BA092A
        endif
		Steamworks.HAuthTicket local9 = param.m_hAuthTicket
		Steamworks.CSteamID _UserID = this._UserID
		System.Boolean local13 = param == 1

		_OnGetAuthSessionTicketResponse.Invoke()

		INSN_184BA092A:
		this._OnGetAuthSessionTicketResponse = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnGameRichPresenceJoinRequested(Steamworks.GameRichPresenceJoinRequested_t param)

		System.String m_rgchConnect = param.m_rgchConnect

		ProjectM.Auth.SteamPlatformSystem/CommandLineData commandLineData = ProjectM.Auth.SteamPlatformSystem.ParseCommandLine()
		System.Int64 local6 = 4
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		System.Object[] local7 = new System.Object[4]

		if (constant13 == 0)
		endif
        

		if ("SteamPlatformSystem -" == 0)
            goto INSN_184BA0488
        endif

		if (local7 == 0)
            goto INSN_184BA070F
        endif

		INSN_184BA0488:
		local7[0] = "SteamPlatformSystem -"

		if ("OnGameRichPresenceJoinRequested" == 0)
            goto INSN_184BA04CC
        endif

		if ("OnGameRichPresenceJoinRequested" == 0)
            goto INSN_184BA072F
        endif

		INSN_184BA04CC:
		local7[1] = "OnGameRichPresenceJoinRequested"

		System.String m_rgchConnect2 = param.m_rgchConnect

		if (m_rgchConnect2 == 0)
            goto INSN_184BA050F
        endif

		if (m_rgchConnect2 == 0)
            goto INSN_184BA074F
        endif

		INSN_184BA050F:
		local7[2] = m_rgchConnect2

		if (constant35 == 0)
            goto INSN_184BA05EB
        endif

		if (constant35 == 0)
            goto INSN_184BA076F
        endif

		INSN_184BA05EB:
		local7[3] = constant35

		System.String string = System.String.Format("{0} {1} - {2}
        Parsed:
        {3}", local7) //(String format, Object[] args)

		UnityEngine.Debug.Log(string) //(Object message)
		ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate onNewLaunchParamsReceived = this.OnNewLaunchParamsReceived

		if (onNewLaunchParamsReceived == 0)
            goto INSN_184BA06F0
        endif

		onNewLaunchParamsReceived.Invoke()

		INSN_184BA06F0:
		return
		throw new System.NullReferenceException()

		INSN_184BA070F:

		INSN_184BA072F:

		INSN_184BA074F:

		INSN_184BA076F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Boolean TryGetInitResult(ProjectM.Auth.PlatformInitState& initState)
		ProjectM.Auth.PlatformInitState _InitState = this._InitState
		initState.value__ = _InitState
		System.Boolean _InitDone = this._InitDone
		return _InitDone



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void GetEncryptedAppTicket(System.Action`2<System.Byte[],ProjectM.Auth.SteamPlatformSystem/PlatformError> callback)
		ProjectM.Auth.SteamPlatformSystem/<>c__DisplayClass63_0 enumeratorInstance = new ProjectM.Auth.SteamPlatformSystem/<>c__DisplayClass63_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.callback = callback
		ulong local6 = 0

		Steamworks.SteamAPICall_t steamAPICall_t = Steamworks.SteamUser.RequestEncryptedAppTicket()
		Steamworks.CallResult`1<Steamworks.EncryptedAppTicketResponse_t> _OnEncryptedAppTicketResponseCallResult = this._OnEncryptedAppTicketResponseCallResult
		Steamworks.CallResult`1/APIDispatchDelegate<Steamworks.EncryptedAppTicketResponse_t> aPIDispatchDelegate = new Steamworks.CallResult`1/APIDispatchDelegate<Steamworks.EncryptedAppTicketResponse_t>()

		aPIDispatchDelegate..ctor(enumeratorInstance, {'<GetEncryptedAppTicket>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		_OnEncryptedAppTicketResponseCallResult.Set(steamAPICall_t, aPIDispatchDelegate) //(SteamAPICall_t hAPICall, APIDispatchDelegate func)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void GetAuthSessionTicket(System.Action`4<System.Boolean,Steamworks.EResult,System.Byte[],Steamworks.CSteamID> onGetAuthSessionTicketResponse)
		this._OnGetAuthSessionTicketResponse = onGetAuthSessionTicketResponse
		Steamworks.HAuthTicket _AuthTicketHandle = this._AuthTicketHandle
		System.UInt32 local4 = _AuthTicketHandle.m_HAuthTicket
		Steamworks.HAuthTicket invalid = Steamworks.HAuthTicket.Invalid

		System.Boolean boolean = Steamworks.HAuthTicket.op_Inequality()

		if (boolean != False)
		    Steamworks.HAuthTicket _AuthTicketHandle2 = this._AuthTicketHandle

		    Steamworks.SteamUser.CancelAuthTicket(_AuthTicketHandle2) //(HAuthTicket hAuthTicket)
		endif
        
		System.Byte[] local9 = new System.Byte[4096]

		if (constant22 != 0)
            goto INSN_184B9F55B
        endif

		INSN_184B9F55B:

		System.String string = System.String.Concat("SteamPlatformSystem -", " Getting Auth Session Ticket!") //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		System.Int32 length = local9.Length

		Steamworks.HAuthTicket authSessionTicket = Steamworks.SteamUser.GetAuthSessionTicket()
		this._AuthTicketHandle = authSessionTicket
		System.UInt32 local16 = authSessionTicket.m_HAuthTicket
		Steamworks.HAuthTicket invalid2 = Steamworks.HAuthTicket.Invalid

		System.Boolean boolean2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.EnumEquals(local16, invalid2) //(T lhs, T rhs)

		if (boolean2 != False)
            goto INSN_184B9F643
        endif

		System.Array.Resize<System.Byte>()
		System.UInt32 _PcbTicketSize = this._PcbTicketSize
		System.Byte[] _AuthSessionTicket = this._AuthSessionTicket

		System.Array.Copy(local9, _AuthSessionTicket, _PcbTicketSize) //(Array sourceArray, Array destinationArray, Int64 length)
		return

		INSN_184B9F643:

		if (constant48 != 0)
            goto INSN_184B9F65F
        endif

		INSN_184B9F65F:

		System.String string2 = System.String.Concat("SteamPlatformSystem -", " Invalid result when trying to get Auth Session Ticket!") //(String str0, String str1)

		UnityEngine.Debug.LogWarning(string2) //(Object message)

		if (constant47 == 0)
            goto INSN_184B9F629
        endif
		ulong local27 = 0
		ulong local28 = 0
		ulong local30 = 0
		Steamworks.CSteamID cSteamID = Steamworks.CSteamID.Nil

		.Invoke(local30, local28, local27, cSteamID) //(T1 arg1, T2 arg2, T3 arg3, T4 arg4)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	Steamworks.EBeginAuthSessionResult BeginAuthSession(System.Byte[] pAuthTicket, System.UInt16 size, System.UInt64 platformId)

		if (constant7 == 0)
		endif
        

		System.String string = System.String.Format("{0} {1} for SteamID: {2}", "SteamPlatformSystem -", "BeginAuthSession", "BeginAuthSession") //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.Log(string) //(Object message)

		Steamworks.EBeginAuthSessionResult eBeginAuthSessionResult = Steamworks.SteamGameServer.BeginAuthSession()
		return eBeginAuthSessionResult



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnValidateAuthTicketResponse(Steamworks.ValidateAuthTicketResponse_t param)
		System.Int64 local2 = 4
		System.Object[] local3 = new System.Object[4]

		if (constant14 == 0)
		endif
        

		if ("SteamPlatformSystem -" == 0)
            goto INSN_184BA2309
        endif

		if (local3 == 0)
            goto INSN_184BA27F3
        endif

		INSN_184BA2309:
		local3[0] = "SteamPlatformSystem -"

		if ("OnValidateAuthTicketResponse" == 0)
            goto INSN_184BA234D
        endif

		if ("OnValidateAuthTicketResponse" == 0)
            goto INSN_184BA2813
        endif

		INSN_184BA234D:
		local3[1] = "OnValidateAuthTicketResponse"

		if ("OnValidateAuthTicketResponse" == 0)
            goto INSN_184BA23A5
        endif

		if ("OnValidateAuthTicketResponse" == 0)
            goto INSN_184BA2833
        endif

		INSN_184BA23A5:
		local3[2] = "OnValidateAuthTicketResponse"

		if ("OnValidateAuthTicketResponse" == 0)
            goto INSN_184BA23FB
        endif

		if ("OnValidateAuthTicketResponse" == 0)
            goto INSN_184BA2853
        endif

		INSN_184BA23FB:
		local3[3] = "OnValidateAuthTicketResponse"

		System.String string = System.String.Format("{0} {1} for SteamID: {2}, Response: {3}", local3) //(String format, Object[] args)

		UnityEngine.Debug.Log(string) //(Object message)
		System.Int32 1 = 1

		if (string != 0)
            goto INSN_184BA2714
        endif

		Steamworks.EUserHasLicenseForAppResult eUserHasLicenseForAppResult = Steamworks.SteamGameServer.UserHasLicenseForApp()
		System.Int32 local11 = eUserHasLicenseForAppResult.value__

		if (eUserHasLicenseForAppResult != 0)
            goto INSN_184BA252C
        endif
		ulong local12 = 0

		if (this._ServerInitSuccess == local12)
            goto INSN_184BA24D2
        endif

		Steamworks.EUserHasLicenseForAppResult eUserHasLicenseForAppResult2 = Steamworks.SteamGameServer.UserHasLicenseForApp()

		if (eUserHasLicenseForAppResult2 != 0)
            goto INSN_184BA24D2
        endif

		INSN_184BA24D2:

		if (this._ServerInitSuccess == False)
            goto INSN_184BA2502
        endif

		Steamworks.EUserHasLicenseForAppResult eUserHasLicenseForAppResult3 = Steamworks.SteamGameServer.UserHasLicenseForApp()

		if (eUserHasLicenseForAppResult3 != 0)
            goto INSN_184BA2502
        endif

		INSN_184BA2502:

		if (this._ServerInitSuccess == False)
            goto INSN_184BA252C
        endif

		Steamworks.EUserHasLicenseForAppResult eUserHasLicenseForAppResult4 = Steamworks.SteamGameServer.UserHasLicenseForApp()

		if (eUserHasLicenseForAppResult4 != 0)
            goto INSN_184BA252C
        endif

		INSN_184BA252C:
		System.Int64 local22 = 5
		System.Object[] local23 = new System.Object[5]

		if (constant65 != 0)
            goto INSN_184BA255C
        endif

		INSN_184BA255C:

		if ("SteamPlatformSystem -" == 0)
            goto INSN_184BA2589
        endif

		if ("SteamPlatformSystem -" == 0)
            goto INSN_184BA2873
        endif

		INSN_184BA2589:
		local23[0] = "SteamPlatformSystem -"

		if ("UserHasLicenseForApp" == 0)
            goto INSN_184BA25CD
        endif

		if ("UserHasLicenseForApp" == 0)
            goto INSN_184BA2893
        endif

		INSN_184BA25CD:
		local23[1] = "UserHasLicenseForApp"

		if ("UserHasLicenseForApp" == 0)
            goto INSN_184BA2624
        endif

		if ("UserHasLicenseForApp" == 0)
            goto INSN_184BA28B3
        endif

		INSN_184BA2624:
		local23[2] = "UserHasLicenseForApp"

		if ("UserHasLicenseForApp" == 0)
            goto INSN_184BA2671
        endif

		if ("UserHasLicenseForApp" == 0)
            goto INSN_184BA28D3
        endif

		INSN_184BA2671:
		local23[3] = "UserHasLicenseForApp"

		if ("UserHasLicenseForApp" == 0)
            goto INSN_184BA26BE
        endif

		if ("UserHasLicenseForApp" == 0)
            goto INSN_184BA28F3
        endif

		INSN_184BA26BE:
		local23[4] = "UserHasLicenseForApp"

		System.String string2 = System.String.Format("{0} {1} for SteamID: {2}, Result: {3}, UserContentFlags: {4}", local23) //(String format, Object[] args)
		ulong local26 = 0

		UnityEngine.Debug.Log(string2) //(Object message)

		INSN_184BA2714:
		ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate onAuthSessionResponse = this.OnAuthSessionResponse

		if (onAuthSessionResponse == 0)
            goto INSN_184BA27CA
        endif

		if (local26 > 9)
            goto INSN_184BA2919
        endif
		 += constant115

		onAuthSessionResponse.Invoke()

		INSN_184BA27CA:
		return
		throw new System.NullReferenceException()

		INSN_184BA27F3:

		INSN_184BA2813:

		INSN_184BA2833:

		INSN_184BA2853:

		INSN_184BA2873:

		INSN_184BA2893:

		INSN_184BA28B3:

		INSN_184BA28D3:

		INSN_184BA28F3:

		INSN_184BA2919:
		System.ArgumentOutOfRangeException argumentOutOfRangeException = new System.ArgumentOutOfRangeException()
		ulong local51 = 0

		argumentOutOfRangeException..ctor("eAuthSessionResponse", local48, local51) //(String paramName, Object actualValue, String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	ProjectM.Auth.AuthSessionResponseEnum GetAuthSessionResponseEnum(Steamworks.EAuthSessionResponse eAuthSessionResponse)

		if (eAuthSessionResponse <= 9)
		    System.Int32 local2 = eAuthSessionResponse.value__
		    this += constant2
		    ulong local3 = 0
		    return local3
		    System.Int64 local4 = 1
		    return local4
		    System.Int64 local5 = 2
		    return local5
		    System.Int64 local6 = 3
		    return local6
		    System.Int64 local7 = 4
		    return local7
		    System.Int64 local8 = 5
		    return local8
		    System.Int64 local9 = 6
		    return local9
		    System.Int64 local10 = 7
		    return local10
		    System.Int64 local11 = 8
		    return local11
		    System.Int64 local12 = 9
		    return local12
		endif
        
		System.ArgumentOutOfRangeException argumentOutOfRangeException = new System.ArgumentOutOfRangeException()

		argumentOutOfRangeException..ctor()
		 += 49
		 += 69
		 += 89
		 += 109
		 += 204



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void CheckLicenseSetFlag(ProjectM.Shared.UserContentFlags& userContent, Steamworks.CSteamID userSteamID, System.UInt32 appId, ProjectM.Shared.UserContentFlags userContentFlag)

		if (this._ServerInitSuccess != False)

		    Steamworks.EUserHasLicenseForAppResult eUserHasLicenseForAppResult = Steamworks.SteamGameServer.UserHasLicenseForApp()

		    if (eUserHasLicenseForAppResult == 0)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnSteamServersConnected(Steamworks.SteamServersConnected_t param)
		this._SteamServerConnected = True

		if (constant5 == 0)
		endif
        

		System.String string = System.String.Concat("SteamPlatformSystem -", " Server connected to Steam successfully!") //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnSteamServersConnectFailure(Steamworks.SteamServerConnectFailure_t pConnectFailure)
		this._SteamServerConnected = False

		if (constant5 == 0)
		endif
        

		System.String string = System.String.Concat("SteamPlatformSystem -", " Server failed to connect to Steam") //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnSteamServersDisconnected(Steamworks.SteamServersDisconnected_t pLoggedOff)
		this._SteamServerConnected = False

		if (constant5 == 0)
		endif
        

		System.String string = System.String.Concat("SteamPlatformSystem -", " Server got logged out of Steam") //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnPolicyResponse(Steamworks.GSPolicyResponse_t param)
		this._ServerPolicyResponse = True

		if (constant11 == 0)
		endif
        
		ulong local2 = 0

		Steamworks.CSteamID steamID = Steamworks.SteamGameServer.GetSteamID()

		System.String string = System.String.Format("{0} {1} - Game server SteamID: {2}", "SteamPlatformSystem -", "OnPolicyResponse", steamID) //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local7 = 0

		System.Boolean boolean = Steamworks.SteamGameServer.BSecure()

		if (boolean != False)
            goto INSN_184BA0D43
        endif

		if (constant25 != boolean)
            goto INSN_184BA0D3A
        endif

		INSN_184BA0D3A:

		INSN_184BA0D43:

		if (constant28 != 0)
            goto INSN_184BA0D5F
        endif

		INSN_184BA0D5F:

		System.String string2 = System.String.Concat("SteamPlatformSystem -", " OnPolicyResponse - Game Server VAC Secure!") //(String str0, String str1)

		UnityEngine.Debug.Log(string2) //(Object message)

		Steamworks.SteamIPAddress_t publicIP = Steamworks.SteamGameServer.GetPublicIP()
		Steamworks.ESteamIPType m_eType = publicIP.m_eType

		if (constant39 != 0)
            goto INSN_184BA0DD8
        endif

		INSN_184BA0DD8:

		System.String string3 = System.String.Format("{0} {1} - Public IP: {2}", "SteamPlatformSystem -", "OnPolicyResponse", "SteamPlatformSystem -") //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.Log(string3) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Boolean UpdateUser(System.UInt64 platformId, System.String name, System.UInt32 score)

		System.Boolean boolean = Steamworks.SteamGameServer.BUpdateUserData()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void SetServerData(ProjectM.ServerBootstrapSystem/MatchmakingServerData serverInitializeData, System.Boolean init, System.Boolean isDedicated)
		ulong local4 = 0

		ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings

		Steamworks.SteamGameServer.SetGameDescription()
		System.Int32 maxConnectedUsers = serverHostSettings.MaxConnectedUsers

		Steamworks.SteamGameServer.SetMaxPlayerCount(maxConnectedUsers) //(Int32 cPlayersMax)
		System.String name = serverHostSettings.Name

		System.Boolean isNullOrEmpty = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>(name) //(IEnumerable`1 source)

		if (isNullOrEmpty == False)
		else
		endif
        

		Steamworks.SteamGameServer.SetServerName("VRising Server") //(String pszServerName)

		Steamworks.SteamGameServer.SetMapName("VRisingWorld") //(String pszMapName)
		System.Boolean hasPassword = serverInitializeData.HasPassword

		Steamworks.SteamGameServer.SetPasswordProtected(hasPassword) //(Boolean bPasswordProtected)
		ulong local17 = 0

		Steamworks.SteamGameServer.SetBotPlayerCount(local17) //(Int32 cBotplayers)

		Steamworks.SteamGameServer.SetGameTags(local17) //(String pchGameTags)

		if (init == False)
            goto INSN_184BA4086
        endif

		if (constant24 != 0)
            goto INSN_184BA3EB4
        endif

		INSN_184BA3EB4:
		ulong local19 = 0

		System.String string = System.String.Concat("SteamPlatformSystem -", " SetServerData - Init!") //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local22 = 0

		System.Int32 networkVersion = GameVersionUtils.GetNetworkVersion()

		System.String string2 = System.String.Format("gv={0},br={1}", networkVersion, local19) //(String format, Object arg0, Object arg1)

		Steamworks.SteamGameServer.SetGameData(string2) //(String pchGameData)

		Steamworks.SteamGameServer.SetDedicatedServer(isDedicated) //(Boolean bDedicated)
		System.String description = serverHostSettings.Description

		this.SetServerDescription(description) //(String description)
		System.Int64 local32 = 1

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Server", local32) //(String name, Boolean includeInactive)

		if (world == 0)
            goto INSN_184BA4086
        endif

		ProjectM.ServerGameSettingsSystem existingSystem = world.GetExistingSystem<ProjectM.ServerGameSettingsSystem>()
		ProjectM.ServerGameSettings _Settings = existingSystem._Settings

		this.SetServerGameSettingsHash(_Settings) //(ServerGameSettings settings)
		ProjectM.ServerGameSettings _Settings2 = existingSystem._Settings

		System.String string3 = .ToString()

		Steamworks.SteamGameServer.SetKeyValue("blood-bound-enabled", string3) //(String pKey, String pValue)
		ProjectM.ServerGameSettings _Settings3 = existingSystem._Settings
		local42 = CastleHeartDamageMode

		System.String string4 = local42.ToString()
		local45 = local42
		_Settings3.CastleHeartDamageMode = local45

		Steamworks.SteamGameServer.SetKeyValue("castle-heart-damage-mode", string4) //(String pKey, String pValue)
		ProjectM.ServerGameSettings _Settings4 = existingSystem._Settings

		ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = .ToStruct()

		this.SetServerSettings()

		INSN_184BA4086:
		System.Boolean hasPassword2 = serverInitializeData.HasPassword

		Steamworks.SteamGameServer.SetAdvertiseServerActive(hasPassword2) //(Boolean bActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void SetServerGameSettingsHash(ProjectM.ServerGameSettings settings)

		System.String string = settings.FullJsonHash()

		Steamworks.SteamGameServer.SetKeyValue("game-settings-hash", string) //(String pKey, String pValue)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void SetServerSettings(ProjectM.ServerGameBalanceSettings settings)
		ulong local2 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)
		ulong local4 = 0

		..ctor(local2, local4) //(NativeList`1 buffer, Int32 bitsOffset)
		ulong local6 = 0

		ProjectM.ServerGameBalanceSettings.Serialize(settings, local2, local6) //(ServerGameBalanceSettings& settings, NetBufferOut& netBuffer, SerializeType serializeType)

		System.Byte[] byteArray = .ToArray()

		System.String string = System.Convert.ToBase64String(byteArray) //(Byte[] inArray)
		System.Int32 m_stringLength = string.m_stringLength
		ulong local11 = 0

		if (m_stringLength > 0)
		    System.Int32 124 = 124

		    System.Int32 int32 = System.Math.Min(124, m_stringLength) //(Int32 val1, Int32 val2)

		    System.String string2 = string.Substring(local11, int32) //(Int32 startIndex, Int32 length)

		    System.String string3 = System.String.Format("settings{0}", local16) //(String format, Object arg0)

		    Steamworks.SteamGameServer.SetKeyValue(string3, string2) //(String pKey, String pValue)
		    local11 += 1
		    local11 += 124
		endif
        

		.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void SetServerDescription(System.String description)
		System.Int32 m_stringLength = description.m_stringLength
		ulong local3 = 0

		if (m_stringLength > 0)
		    System.Int32 120 = 120

		    System.Int32 int32 = System.Math.Min(120, m_stringLength) //(Int32 val1, Int32 val2)

		    System.String string = description.Substring(local3, int32) //(Int32 startIndex, Int32 length)

		    System.String string2 = System.String.Format("desc{0}", local8) //(String format, Object arg0)

		    Steamworks.SteamGameServer.SetKeyValue(string2, string) //(String pKey, String pValue)
		    local3 += 1
		    local3 += 120
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void DebugStartHeartbeat()
		ulong local1 = 0
		ulong local2 = 0

		ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings
		System.Int32 maxConnectedUsers = serverHostSettings.MaxConnectedUsers

		Steamworks.SteamGameServer.SetMaxPlayerCount(maxConnectedUsers) //(Int32 cPlayersMax)

		System.Guid guid = System.Guid.NewGuid()

		System.String string = .ToString()

		Steamworks.SteamGameServer.SetGameDescription(string) //(String pszGameDescription)
		System.String name = serverHostSettings.Name

		Steamworks.SteamGameServer.SetServerName(name) //(String pszServerName)

		Steamworks.SteamGameServer.SetMapName("VRisingWorld") //(String pszMapName)
		ulong local16 = 0

		Steamworks.SteamGameServer.SetPasswordProtected(local16) //(Boolean bPasswordProtected)

		Steamworks.SteamGameServer.SetDedicatedServer(True) //(Boolean bDedicated)

		Steamworks.SteamGameServer.SetAdvertiseServerActive(True) //(Boolean bActive)
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()

		list.Add("pvp") //(T item)

		list.Add("std") //(T item)

		list.Add("off") //(T item)

		list.Add("sal_mi") //(T item)
		ulong local20 = 0

		System.Int32 networkVersion = GameVersionUtils.GetNetworkVersion()

		System.String string2 = System.String.Format("gameversion={0}", networkVersion) //(String format, Object arg0)

		Steamworks.SteamGameServer.SetGameData(string2) //(String pchGameData)

		System.String string3 = System.String.Join(",", list) //(String separator, IEnumerable`1 values)

		Steamworks.SteamGameServer.SetGameTags(string3) //(String pchGameTags)
		System.String description = serverHostSettings.Description

		this.SetServerDescription(description) //(String description)
		ProjectM.ServerGameSettings serverGameSettings = new ProjectM.ServerGameSettings()

		serverGameSettings..ctor()
		ulong local33 = 0
		System.String localPath = ProjectM.ServerGameSettings.LocalPath

		serverGameSettings.LoadFromFile(localPath, local33) //(String filePath, Boolean logIfFileDoesntExist)

		System.String string4 = serverGameSettings.FullJsonHash()

		Steamworks.SteamGameServer.SetKeyValue("game-settings-hash", string4) //(String pKey, String pValue)

		System.String string5 = .ToString()

		Steamworks.SteamGameServer.SetKeyValue("blood-bound-enabled", string5) //(String pKey, String pValue)
		local42 = CastleHeartDamageMode

		System.String string6 = local42.ToString()
		local45 = local42
		serverGameSettings.CastleHeartDamageMode = local45

		Steamworks.SteamGameServer.SetKeyValue("castle-heart-damage-mode", string6) //(String pKey, String pValue)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void CancelAuthTicket(System.UInt32 authTicket)

		if (this._ServerInitSuccess != False)

		    if (constant6 == 0)
		    endif
            

		    System.String string = System.String.Concat("SteamPlatformSystem -", " CancelAuthTicket") //(String str0, String str1)

		    UnityEngine.Debug.Log(string) //(Object message)

		    Steamworks.SteamGameServer.CancelAuthTicket()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void EndAuthSession(System.UInt64 platformId)

		if (this._ServerInitSuccess != False)

		    if (constant8 == 0)
		    endif
            

		    System.String string = System.String.Format("{0} {1} platformId: {2}", "SteamPlatformSystem -", "EndAuthSession", "{0} {1} platformId: {2}") //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.Log(string) //(Object message)

		    Steamworks.SteamGameServer.EndAuthSession()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Boolean TryGetPersonaName(System.String& name)

		if (this._IsClient != False)

		    if (this._ClientInitSuccess != False)
		        ulong local2 = 0

		        System.String personaName = Steamworks.SteamFriends.GetPersonaName()
		        name. = personaName
		        return True
		    endif
            
		    ulong local5 = 0
		    return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Boolean TryGetPlatformId(System.UInt64& platformId)

		if (this._IsClient != False)

		    if (this._ClientInitSuccess != False)
		        Steamworks.CSteamID _UserID = this._UserID
		        platformId.m_value = _UserID
		        return True
		    endif
            
		    ulong local3 = 0
		    return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	Steamworks.HServerListRequest RequestInternetServerList(ProjectM.Auth.SteamPlatformSystem/RequestServerListOptions options, System.Action`1<ProjectM.Auth.ServerListEntryData> onServerResponse, System.Action`1<Steamworks.EMatchMakingServerResponse> onRefreshComplete)
		ulong local5 = 0
		this._OnServerResponse = onServerResponse
		this._OnRefreshComplete = onRefreshComplete

		System.Boolean currentBetaName = Steamworks.SteamApps.GetCurrentBetaName()
		ulong local8 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GeneralSettings general = clientSettings.General
		System.String branchOverride = general.BranchOverride

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(branchOverride) //(String value)

		if (isNullOrWhiteSpace == False)
		    System.Int32 3 = 3

		    System.Boolean boolean = branchOverride.Equals("default", 3) //(String value, StringComparison comparisonType)
		endif
        
		System.Collections.Generic.List`1<Steamworks.MatchMakingKeyValuePair_t> list = new System.Collections.Generic.List`1<Steamworks.MatchMakingKeyValuePair_t>()

		list..ctor()

		list.Add()

		list.Add()

		list.Add()
		ulong local17 = 0

		System.Int32 networkVersion = GameVersionUtils.GetNetworkVersion()

		System.String string = System.String.Format("gv={0}", networkVersion) //(String format, Object arg0)

		list.Add()

		System.String string2 = System.String.Concat("br=", "gamedataand") //(String str0, String str1)

		list.Add()

		Steamworks.MatchMakingKeyValuePair_t[] matchMakingKeyValuePair_tArray = list.ToArray()
		System.Int32 length = matchMakingKeyValuePair_tArray.Length
		Steamworks.ISteamMatchmakingServerListResponse _ServerListResponse = this._ServerListResponse
		Steamworks.AppId_t aPP_ID = this.APP_ID

		Steamworks.HServerListRequest hServerListRequest = Steamworks.SteamMatchmakingServers.RequestInternetServerList(aPP_ID, matchMakingKeyValuePair_tArray, length, _ServerListResponse) //(AppId_t iApp, MatchMakingKeyValuePair_t[] ppchFilters, UInt32 nFilters, ISteamMatchmakingServerListResponse pRequestServersResponse)
		Steamworks.ISteamMatchmakingServerListResponse _ServerListResponse2 = this._ServerListResponse
		Steamworks.AppId_t aPP_ID2 = this.APP_ID

		Steamworks.HServerListRequest hServerListRequest2 = Steamworks.SteamMatchmakingServers.RequestLANServerList(aPP_ID2, _ServerListResponse2) //(AppId_t iApp, ISteamMatchmakingServerListResponse pRequestServersResponse)
		System.Object[] local32 = new System.Object[4]

		if (constant63 != local5)
            goto INSN_184BA3965
        endif

		INSN_184BA3965:

		if ("SteamPlatformSystem -" == 0)
            goto INSN_184BA3992
        endif

		if ("SteamPlatformSystem -" == 0)
            goto INSN_184BA3AE7
        endif

		INSN_184BA3992:
		local32[0] = "SteamPlatformSystem -"

		if ("RequestInternetServerList" == 0)
            goto INSN_184BA39D6
        endif

		if ("RequestInternetServerList" == 0)
            goto INSN_184BA3B07
        endif

		INSN_184BA39D6:
		local32[1] = "RequestInternetServerList"
		Steamworks.AppId_t aPP_ID3 = this.APP_ID

		if (aPP_ID3 == 0)
            goto INSN_184BA3A28
        endif

		if (aPP_ID3 == 0)
            goto INSN_184BA3B27
        endif

		INSN_184BA3A28:
		local32[2] = aPP_ID3

		if (aPP_ID3 == 0)
            goto INSN_184BA3A75
        endif

		if (aPP_ID3 == 0)
            goto INSN_184BA3B47
        endif

		INSN_184BA3A75:
		local32[3] = aPP_ID3

		System.String string3 = System.String.Format("{0} {1} - AppId: {2}, Filters: {3}", local32) //(String format, Object[] args)

		UnityEngine.Debug.Log(string3) //(Object message)
		return hServerListRequest
		throw new System.NullReferenceException()

		INSN_184BA3AE7:

		INSN_184BA3B07:

		INSN_184BA3B27:

		INSN_184BA3B47:



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	Steamworks.HServerListRequest RequestLANServerList(System.Action`1<ProjectM.Auth.ServerListEntryData> onServerResponse, System.Action`1<Steamworks.EMatchMakingServerResponse> onRefreshComplete)
		this._OnServerResponse = onServerResponse
		this._OnRefreshComplete = onRefreshComplete

		if (constant9 == 0)
		endif
        
		Steamworks.AppId_t aPP_ID = this.APP_ID

		System.String string = System.String.Format("{0} {1} - AppId: {2}", "SteamPlatformSystem -", "RequestLANServerList", aPP_ID) //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.Log(string) //(Object message)
		Steamworks.ISteamMatchmakingServerListResponse _ServerListResponse = this._ServerListResponse
		Steamworks.AppId_t aPP_ID2 = this.APP_ID

		Steamworks.HServerListRequest hServerListRequest = Steamworks.SteamMatchmakingServers.RequestLANServerList(aPP_ID2, _ServerListResponse) //(AppId_t iApp, ISteamMatchmakingServerListResponse pRequestServersResponse)
		return hServerListRequest



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void CancelServerListRequest(Steamworks.HServerListRequest hServerListRequest)
		Steamworks.HServerListRequest invalid = Steamworks.HServerListRequest.Invalid

		System.Boolean boolean = Steamworks.HServerListRequest.op_Equality(hServerListRequest, invalid) //(HServerListRequest x, HServerListRequest y)

		if (boolean == False)

		    Steamworks.SteamMatchmakingServers.CancelQuery(hServerListRequest) //(HServerListRequest hRequest)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Boolean IsRefreshing(Steamworks.HServerListRequest hServerListRequest)
		Steamworks.HServerListRequest invalid = Steamworks.HServerListRequest.Invalid

		System.Boolean boolean = Steamworks.HServerListRequest.op_Equality(hServerListRequest, invalid) //(HServerListRequest x, HServerListRequest y)

		if (boolean == False)

		    System.Boolean isRefreshing = Steamworks.SteamMatchmakingServers.IsRefreshing(hServerListRequest) //(HServerListRequest hRequest)
		    return isRefreshing
		endif
        
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void GetFriendSessions(System.Collections.Generic.List`1<ProjectM.Auth.FriendSession>& output)
		ulong local2 = 0
		ulong local3 = 0

		.Clear()
		System.Int32 4 = 4

		System.Int32 friendCount = Steamworks.SteamFriends.GetFriendCount(4) //(EFriendFlags iFriendFlags)

		if (friendCount > 0)
		    System.Int32 4 = 4

		    Steamworks.CSteamID friendByIndex = Steamworks.SteamFriends.GetFriendByIndex(local3, 4) //(Int32 iFriend, EFriendFlags iFriendFlags)

		    System.String friendRichPresence = Steamworks.SteamFriends.GetFriendRichPresence(friendByIndex, "session_id") //(CSteamID steamIDFriend, String pchKey)

		    System.String friendPersonaName = Steamworks.SteamFriends.GetFriendPersonaName(friendByIndex) //(CSteamID steamIDFriend)
		    System.Int32 m_stringLength = friendPersonaName.m_stringLength
		    m_stringLength += m_stringLength
		    System.Int64 local13 = 3

		    System.Int32 int32 = Steamworks.SteamUtils.FilterText()

		    .Add()
		    local3 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void GetFriendServers(System.Action`1<ProjectM.Auth.ServerListEntryData> onPingComplete)
		ulong local4 = 0
		ulong local7 = 0
		System.Int32 4 = 4

		System.Int32 friendCount = Steamworks.SteamFriends.GetFriendCount(4) //(EFriendFlags iFriendFlags)

		if (friendCount > 0)
		    System.Int32 4 = 4

		    Steamworks.CSteamID friendByIndex = Steamworks.SteamFriends.GetFriendByIndex(local4, 4) //(Int32 iFriend, EFriendFlags iFriendFlags)

		    System.String friendRichPresence = Steamworks.SteamFriends.GetFriendRichPresence(friendByIndex, "connect") //(CSteamID steamIDFriend, String pchKey)

		    ProjectM.Auth.SteamPlatformSystem/CommandLineData commandLineData = ProjectM.Auth.SteamPlatformSystem.ParseCommandLine()
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.
		      = commandLineData.

		    System.Boolean isIPv4 = .IsIPv4

		    if (isIPv4 != False)
		        ulong local18 = 0
		          = isIPv4.
		          = isIPv4.
		          = isIPv4.
		          = isIPv4.
		          = isIPv4.
		          = isIPv4.
		          = isIPv4.
		          = isIPv4.
		          = isIPv4.
		          = isIPv4.
		          = isIPv4.
		          = isIPv4.
		          = isIPv4.

		        System.String string = .ToString()

		        System.Boolean boolean = Stunlock.Network.IPUtility.TryParseStringToIp(string, local18) //(String IP, UInt32& ip)

		        if (boolean != False)
		              = boolean.
		            string. = constant34
		              = boolean.
		            string. = 
		              = boolean.
		            string. = constant34
		              = boolean.
		            string. = 
		              = boolean.
		            string. = constant34
		              = boolean.
		            string. = 
		              = boolean.
		            string. = constant34
		            string. = 
		              = boolean.
		            string. = constant35
		              = boolean.
		            string.m_stringLength = 
		              = boolean.
		            string. = constant35
		              = boolean.
		            string. = 
		              = boolean.
		              = boolean.
		            string. = constant35
		            string. = 
		            string. = boolean

		            this.PingServer()
		        endif
                
		        local4 += 1
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	static ProjectM.Auth.SteamPlatformSystem/CommandLineData ParseCommandLine(System.String commandLine)
		. = 18446744073709551614
		ulong local1 = 0
		ulong local4 = 0
		System.Int32 1 = 1
		System.Char[] local7 = new System.Char[0]
		System.Int64 local8 = 38
		local7[0] = local8

		System.String[] stringArray = il2cppMethodInfo.Split()
		System.String empty = System.String.Empty

		if (local4 < stringArray.Length)
		    System.String string = stringArray[local4]
		    System.Int64 local13 = 61

		    System.Int32 int32 = string.IndexOf(local13) //(Char value)

		    if (int32 != -1)
		        System.String string2 = stringArray[local4]
		        ulong local18 = 0

		        System.String string3 = string2.Substring(local18, int32) //(Int32 startIndex, Int32 length)
		        System.String string4 = stringArray[local4]
		        System.Int32 local21 = int32 + 1

		        System.String string5 = string4.Substring(local21) //(Int32 startIndex)

		        System.Boolean boolean = System.String.Equals(string3, "connect") //(String a, String b)

		        if (boolean != False)

		            System.Byte[] byteArray = StunShared.StunBase64Utils.DecodeSafe(string5) //(String input)
		            System.Int64 local28 = 3

		            ..ctor()
		            ulong local29 = 0
		            ulong local30 = 0

		            ..ctor(local1, local28, local30) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)

		            Stunlock.Network.ConnectAddress connectAddress = Stunlock.Network.ConnectAddress.Deserialize()
		              = connectAddress.
		            System.Byte byte0028 = connectAddress.Address.bytes.byte0028

		            Stunlock.Network.ConnectAddress connectAddress2 = Stunlock.Network.ConnectAddress.Deserialize()
		              = connectAddress2.
		            System.Byte byte00282 = connectAddress2.Address.bytes.byte0028

		            System.UInt16 uInt16 = .ReadUInt16()

		            System.Boolean boolean2 = .ReadBoolean()
		            ulong local43 = 0

		            ..ctor()
		            local4 += 1
		            throw new System.MissingMethodException()

		            if (local4 != 0)
                        goto INSN_184BA33A3
                    endif

		            if (local4 != 0)
		                System.Int32 -1 = 4294967295
		            endif
                    

		            if (local4 == 0)
                        goto INSN_184BA2F8C
                    endif

		            System.String string6 = local4.ToString()

		            INSN_184BA2F8C:
		            ulong local54 = 0

		            System.String string7 = System.String.Concat("Steam - Failed to parse connect string: ", string5, " to addresses. Exception: ", local54) //(String str0, String str1, String str2, String str3)

		            UnityEngine.Debug.Log(string7) //(Object message)
		        endif
                
		        local4 += 1
		    endif
            

		    if ( == 0)
                goto INSN_184BA3296
            endif
		    System.String local57 = stringArray[0]
		    System.String local58 = stringArray[2]
		    System.String local59 = stringArray[4]
		    System.String local60 = stringArray[6]
		    System.String local61 = stringArray[8]
		    System.String local62 = stringArray[10]
		    System.String local63 = stringArray[0]
		    System.String local64 = stringArray[2]
		    System.String local65 = stringArray[4]
		    System.String local66 = stringArray[6]
		    System.String local67 = stringArray[8]

		    Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString128.op_Implicit()
		      = fixedString128.
		    System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		    System.Byte byte00142 = fixedString128.bytes.offset0032.byte0014
		    System.Byte byte00143 = fixedString128.bytes.offset0048.byte0014
		    System.Byte byte00144 = fixedString128.bytes.offset0064.byte0014
		    System.Byte byte00145 = fixedString128.bytes.offset0080.byte0014
		    System.Byte byte00146 = fixedString128.bytes.offset0096.byte0014

		    ..ctor()

		    INSN_184BA3296:
		    return constant84
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void CancelExistingPing()
		Steamworks.HServerQuery _PingQuery = this._PingQuery

		Steamworks.SteamMatchmakingServers.CancelServerQuery(_PingQuery) //(HServerQuery hServerQuery)
		Steamworks.HServerQuery invalid = Steamworks.HServerQuery.Invalid
		this._PingQuery = invalid
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void PingServer(System.UInt32 ip, System.UInt16 port, System.Action`1<ProjectM.Auth.ServerListEntryData> onPingComplete)
		Steamworks.HServerQuery _PingQuery = this._PingQuery
		ulong local5 = 0
		System.Int32 local7 = _PingQuery.m_HServerQuery
		Steamworks.HServerQuery invalid = Steamworks.HServerQuery.Invalid

		System.Boolean boolean = Steamworks.HServerQuery.op_Inequality()

		if (boolean == False)
		    Steamworks.ISteamMatchmakingPingResponse _PingResponse = this._PingResponse

		    Steamworks.HServerQuery hServerQuery = Steamworks.SteamMatchmakingServers.PingServer(ip, port, _PingResponse) //(UInt32 unIP, UInt16 usPort, ISteamMatchmakingPingResponse pRequestServersResponse)
		    this._PingQuery = hServerQuery
		    this._OnPingComplete = onPingComplete
		    return
		endif
        
		System.Collections.Generic.Queue`1<ProjectM.Auth.SteamPlatformSystem/PingRequest> _QueuedPingRequests = this._QueuedPingRequests
		ulong local14 = 0

		_QueuedPingRequests.Enqueue()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	ProjectM.Auth.ServerListEntryData GameServerItemToListEntryData(Steamworks.gameserveritem_t server)
		ulong local2 = 0

		System.String connectionAddressString = .GetConnectionAddressString()

		System.String string = Stunlock.Network.IPUtility.IpToString()

		System.String gameTags = il2cppMethodInfo.GetGameTags()

		System.String string2 = gameTags.ToLowerInvariant()
		System.Int64 local15 = 1
		System.Char[] local16 = new System.Char[1]
		System.Int64 local17 = 44
		local16[0] = local17

		System.String[] stringArray = string2.Split()
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor(stringArray) //(IEnumerable`1 collection)

		System.String serverName = il2cppMethodInfo.GetServerName()

		System.String gameDescription = il2cppMethodInfo.GetGameDescription()

		System.String string3 = System.String.Format("cs{0}", local25) //(String format, Object arg0)

		System.Boolean boolean = list.Contains(string3) //(T item)

		if (boolean == False)
		    local15 += 1
		else
		endif
        
		System.Int32 m_stringLength = serverName.m_stringLength
		Steamworks.CSteamID cSteamID = Steamworks.CSteamID.Nil
		m_stringLength += m_stringLength
		System.Int64 local32 = 3

		System.Int32 int32 = Steamworks.SteamUtils.FilterText()

		System.Boolean boolean2 = list.Contains("off") //(T item)

		System.Boolean boolean3 = list.Contains("ded") //(T item)

		System.Boolean boolean4 = list.Contains("std") //(T item)

		System.Boolean boolean5 = list.Contains("pvp") //(T item)

		if (boolean5 != False)
            goto INSN_184B9F1A1
        endif

		System.Boolean boolean6 = list.Contains("pve") //(T item)

		INSN_184B9F1A1:

		System.Boolean boolean7 = list.Contains("sal_hi") //(T item)

		if (boolean7 != False)
            goto INSN_184B9F218
        endif

		System.Boolean boolean8 = list.Contains("sal_mi") //(T item)
		System.Boolean local47 = boolean8 != False

		INSN_184B9F218:

		System.Boolean boolean9 = list.Contains("hc") //(T item)

		System.Boolean boolean10 = list.Contains("old") //(T item)
		this. = 0
		this.m_StatePtr = string
		this._AppID = 0
		this._AuthSessionTicket = string
		this._PcbTicketSize = 0
		this._GetAuthSessionTicketResponse = string
		this._OnGameRichPresenceJoinRequested = 0
		this._CallbackSteamServersConnected = string
		this._CallbackPolicyResponse = 0
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnServerResponded(Steamworks.HServerListRequest hRequest, System.Int32 iServer)
		System.Object[] local4 = new System.Object[5]

		if (constant16 == 0)
		endif
        

		if ("SteamPlatformSystem -" == 0)
            goto INSN_184BA17AB
        endif

		if (local4 == 0)
            goto INSN_184BA1DDC
        endif

		INSN_184BA17AB:
		local4[0] = "SteamPlatformSystem -"

		if ("OnServerResponded" == 0)
            goto INSN_184BA17EF
        endif

		if ("OnServerResponded" == 0)
            goto INSN_184BA1DFC
        endif

		INSN_184BA17EF:
		local4[1] = "OnServerResponded"

		if ("OnServerResponded" == 0)
            goto INSN_184BA183E
        endif

		if ("OnServerResponded" == 0)
            goto INSN_184BA1E1C
        endif

		INSN_184BA183E:
		local4[2] = "OnServerResponded"

		if ("OnServerResponded" == 0)
            goto INSN_184BA188D
        endif

		if ("OnServerResponded" == 0)
            goto INSN_184BA1E3C
        endif

		INSN_184BA188D:
		local4[3] = "OnServerResponded"

		if ("OnServerResponded" == 0)
            goto INSN_184BA18DC
        endif

		if ("OnServerResponded" == 0)
            goto INSN_184BA1E5C
        endif

		INSN_184BA18DC:
		local4[4] = "OnServerResponded"

		System.String string = System.String.Format("{0} {1} - Handle: {2}, Request: {3}, iServer: {4}", local4) //(String format, Object[] args)

		UnityEngine.Debug.Log(string) //(Object message)
		Steamworks.HServerListRequest invalid = Steamworks.HServerListRequest.Invalid

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184BA1DC8
        endif

		Steamworks.gameserveritem_t serverDetails = Steamworks.SteamMatchmakingServers.GetServerDetails(hRequest, iServer) //(HServerListRequest hRequest, Int32 iServer)
		Steamworks.servernetadr_t m_NetAdr = serverDetails.m_NetAdr

		System.String connectionAddressString = .GetConnectionAddressString()
		System.Int32 m_nPlayers = serverDetails.m_nPlayers
		System.Int32 m_nMaxPlayers = serverDetails.m_nMaxPlayers
		System.Int32 m_nPing = serverDetails.m_nPing
		System.UInt32 m_ulTimeLastPlayed = serverDetails.m_ulTimeLastPlayed

		System.String gameTags = serverDetails.GetGameTags()

		System.String serverName = serverDetails.GetServerName()
		System.Object[] local23 = new System.Object[10]

		if (constant72 != 0)
            goto INSN_184BA1A2B
        endif

		INSN_184BA1A2B:

		if ("SteamPlatformSystem -" == 0)
            goto INSN_184BA1A58
        endif

		if ("SteamPlatformSystem -" == 0)
            goto INSN_184BA1E7C
        endif

		INSN_184BA1A58:
		local23[0] = "SteamPlatformSystem -"

		if ("OnServerResponded" == 0)
            goto INSN_184BA1A9C
        endif

		if ("OnServerResponded" == 0)
            goto INSN_184BA1E9C
        endif

		INSN_184BA1A9C:
		local23[1] = "OnServerResponded"

		if ("OnServerResponded" == 0)
            goto INSN_184BA1AEB
        endif

		if ("OnServerResponded" == 0)
            goto INSN_184BA1EBC
        endif

		INSN_184BA1AEB:
		local23[2] = "OnServerResponded"

		if (connectionAddressString == 0)
            goto INSN_184BA1B21
        endif

		if ("OnServerResponded" == 0)
            goto INSN_184BA1EDC
        endif

		INSN_184BA1B21:
		local23[3] = connectionAddressString

		if (m_nPlayers == 0)
            goto INSN_184BA1B73
        endif

		if (m_nPlayers == 0)
            goto INSN_184BA1EFC
        endif

		INSN_184BA1B73:
		local23[4] = m_nPlayers
		m_nPlayers = m_nMaxPlayers

		if (m_nMaxPlayers == 0)
            goto INSN_184BA1BC5
        endif

		if (m_nMaxPlayers == 0)
            goto INSN_184BA1F1C
        endif

		INSN_184BA1BC5:
		local23[5] = m_nPlayers
		m_nPlayers = m_nPing

		if (m_nPing == 0)
            goto INSN_184BA1C17
        endif

		if (m_nPing == 0)
            goto INSN_184BA1F3C
        endif

		INSN_184BA1C17:
		local23[6] = m_nPlayers

		if (m_ulTimeLastPlayed == 0)
            goto INSN_184BA1C69
        endif

		if (m_ulTimeLastPlayed == 0)
            goto INSN_184BA1F5C
        endif

		INSN_184BA1C69:
		local23[7] = m_ulTimeLastPlayed

		if (gameTags == 0)
            goto INSN_184BA1C9F
        endif

		if (m_ulTimeLastPlayed == 0)
            goto INSN_184BA1F7C
        endif

		INSN_184BA1C9F:
		local23[8] = gameTags

		if (serverName == 0)
            goto INSN_184BA1CD5
        endif

		if (m_ulTimeLastPlayed == 0)
            goto INSN_184BA1F9C
        endif

		INSN_184BA1CD5:
		local23[9] = serverName

		System.String string2 = System.String.Format("{0} {1} - [{2}] NetAdr: {3}, Players: {4}/{5}, Ping: {6}, LastPlayed: {7}, Tags: {8}, Name: ({9})", local23) //(String format, Object[] args)

		UnityEngine.Debug.Log(string2) //(Object message)
		  = string2.

		if (string2 == 0)
            goto INSN_184BA1DB0
        endif

		ProjectM.Auth.ServerListEntryData serverListEntryData = string2.GameServerItemToListEntryData()
		System.String ipAddress = serverListEntryData.IpAddress

		string2.Invoke()

		INSN_184BA1DB0:

		INSN_184BA1DC8:
		return
		throw new System.NullReferenceException()

		INSN_184BA1DDC:

		INSN_184BA1DFC:

		INSN_184BA1E1C:

		INSN_184BA1E3C:

		INSN_184BA1E5C:

		INSN_184BA1E7C:

		INSN_184BA1E9C:

		INSN_184BA1EBC:

		INSN_184BA1EDC:

		INSN_184BA1EFC:

		INSN_184BA1F1C:

		INSN_184BA1F3C:

		INSN_184BA1F5C:

		INSN_184BA1F7C:

		INSN_184BA1F9C:



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	ProjectM.GameModeType GameModeFromTags(System.Collections.Generic.List`1<System.String> tags)

		System.Boolean boolean = tags.Contains("pvp") //(T item)

		if (boolean == False)

		    System.Boolean boolean2 = tags.Contains("pve") //(T item)
		    ulong local4 = 0
		    return local4
		endif
        
		return 1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	ProjectM.Network.ServerActivityLevel ServerActivityLevelFromTags(System.Collections.Generic.List`1<System.String> tags)

		System.Boolean boolean = tags.Contains("sal_hi") //(T item)

		if (boolean == False)

		    System.Boolean boolean2 = tags.Contains("sal_mi") //(T item)
		    System.Boolean local4 = boolean2 != False
		    return local4
		endif
        
		return 2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnServerFailedToRespond(Steamworks.HServerListRequest hRequest, System.Int32 iServer)

		Steamworks.gameserveritem_t serverDetails = Steamworks.SteamMatchmakingServers.GetServerDetails(hRequest, iServer) //(HServerListRequest hRequest, Int32 iServer)
		System.Object[] local5 = new System.Object[7]

		if (constant12 == 0)
		endif
        

		if ("SteamPlatformSystem -" == 0)
            goto INSN_184BA138A
        endif

		if (local5 == 0)
            goto INSN_184BA15BB
        endif

		INSN_184BA138A:
		local5[0] = "SteamPlatformSystem -"

		if ("OnServerFailedToRespond" == 0)
            goto INSN_184BA13CE
        endif

		if ("OnServerFailedToRespond" == 0)
            goto INSN_184BA15DB
        endif

		INSN_184BA13CE:
		local5[1] = "OnServerFailedToRespond"

		if ("OnServerFailedToRespond" == 0)
            goto INSN_184BA141D
        endif

		if ("OnServerFailedToRespond" == 0)
            goto INSN_184BA15FB
        endif

		INSN_184BA141D:
		local5[2] = "OnServerFailedToRespond"

		if ("OnServerFailedToRespond" == 0)
            goto INSN_184BA146C
        endif

		if ("OnServerFailedToRespond" == 0)
            goto INSN_184BA161B
        endif

		INSN_184BA146C:
		local5[3] = "OnServerFailedToRespond"

		if ("OnServerFailedToRespond" == 0)
            goto INSN_184BA14BB
        endif

		if ("OnServerFailedToRespond" == 0)
            goto INSN_184BA163B
        endif

		INSN_184BA14BB:
		local5[4] = "OnServerFailedToRespond"

		System.String connectionAddressString = .GetConnectionAddressString()

		if (connectionAddressString == 0)
            goto INSN_184BA1508
        endif

		if (connectionAddressString == 0)
            goto INSN_184BA165B
        endif

		INSN_184BA1508:
		local5[5] = connectionAddressString

		System.String queryAddressString = .GetQueryAddressString()

		if (queryAddressString == 0)
            goto INSN_184BA154C
        endif

		if (queryAddressString == 0)
            goto INSN_184BA167B
        endif

		INSN_184BA154C:
		local5[6] = queryAddressString

		System.String string = System.String.Format("{0} {1} - Handle: {2}, Request: {3}, iServer: {4}, ServerAddr: {5}, QueryAddr: {6}", local5) //(String format, Object[] args)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_184BA15BB:

		INSN_184BA15DB:

		INSN_184BA15FB:

		INSN_184BA161B:

		INSN_184BA163B:

		INSN_184BA165B:

		INSN_184BA167B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnRefreshComplete(Steamworks.HServerListRequest hRequest, Steamworks.EMatchMakingServerResponse response)
		System.Int32 local3 = response.value__

		System.Int32 serverCount = Steamworks.SteamMatchmakingServers.GetServerCount(hRequest) //(HServerListRequest hRequest)
		System.Object[] local6 = new System.Object[5]

		if (constant13 == 0)
		endif
        

		if ("SteamPlatformSystem -" == 0)
            goto INSN_184BA0F5B
        endif

		if (local6 == 0)
            goto INSN_184BA1123
        endif

		INSN_184BA0F5B:
		local6[0] = "SteamPlatformSystem -"

		if ("OnRefreshComplete" == 0)
            goto INSN_184BA0F9F
        endif

		if ("OnRefreshComplete" == 0)
            goto INSN_184BA1143
        endif

		INSN_184BA0F9F:
		local6[1] = "OnRefreshComplete"

		if ("OnRefreshComplete" == 0)
            goto INSN_184BA0FEE
        endif

		if ("OnRefreshComplete" == 0)
            goto INSN_184BA1163
        endif

		INSN_184BA0FEE:
		local6[2] = "OnRefreshComplete"

		if ("OnRefreshComplete" == 0)
            goto INSN_184BA103C
        endif

		if ("OnRefreshComplete" == 0)
            goto INSN_184BA1183
        endif

		INSN_184BA103C:
		local6[3] = "OnRefreshComplete"

		if ("OnRefreshComplete" == 0)
            goto INSN_184BA108B
        endif

		if ("OnRefreshComplete" == 0)
            goto INSN_184BA11A3
        endif

		INSN_184BA108B:
		local6[4] = "OnRefreshComplete"

		System.String string = System.String.Format("{0} {1} - Handle: {2}, Response: {3}, Server Count: {4}", local6) //(String format, Object[] args)

		UnityEngine.Debug.Log(string) //(Object message)
		System.Action`1<Steamworks.EMatchMakingServerResponse> _OnRefreshComplete = this._OnRefreshComplete

		if (_OnRefreshComplete == 0)
            goto INSN_184BA10FB
        endif

		_OnRefreshComplete.Invoke()

		INSN_184BA10FB:

		Steamworks.SteamMatchmakingServers.ReleaseRequest(hRequest) //(HServerListRequest hServerListRequest)
		return
		throw new System.NullReferenceException()

		INSN_184BA1123:

		INSN_184BA1143:

		INSN_184BA1163:

		INSN_184BA1183:

		INSN_184BA11A3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void GetServerRules(System.UInt32 ip, System.UInt16 port, System.Action`2<System.String,System.String> onRulesResponded, System.Action onRulesFailedToRespond, System.Action onRulesRefreshComplete)
		this._OnRulesResponded = onRulesResponded
		this._OnRulesRefreshedCompleted = 0
		this._OnRulesFailedToRespond = 0
		Steamworks.HServerQuery _ServerRulesHandle = this._ServerRulesHandle

		Steamworks.SteamMatchmakingServers.CancelServerQuery(_ServerRulesHandle) //(HServerQuery hServerQuery)
		Steamworks.ISteamMatchmakingRulesResponse _RulesResponse = this._RulesResponse

		Steamworks.HServerQuery hServerQuery = Steamworks.SteamMatchmakingServers.ServerRules(ip, port, _RulesResponse) //(UInt32 unIP, UInt16 usPort, ISteamMatchmakingRulesResponse pRequestServersResponse)
		this._ServerRulesHandle = hServerQuery
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void CancelServerRules()
		Steamworks.HServerQuery _ServerRulesHandle = this._ServerRulesHandle
		System.Int32 local3 = _ServerRulesHandle.m_HServerQuery
		Steamworks.HServerQuery invalid = Steamworks.HServerQuery.Invalid

		System.Boolean boolean = Steamworks.HServerQuery.op_Inequality()

		if (boolean != False)
		    Steamworks.HServerQuery _ServerRulesHandle2 = this._ServerRulesHandle

		    Steamworks.SteamMatchmakingServers.CancelServerQuery(_ServerRulesHandle2) //(HServerQuery hServerQuery)
		    Steamworks.HServerQuery invalid2 = Steamworks.HServerQuery.Invalid
		    this._ServerRulesHandle = invalid2
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnServerResponded(Steamworks.gameserveritem_t server)



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnServerFailedToRespond()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnAddPlayerToList(System.String pchName, System.Int32 nScore, System.Single flTimePlayed)



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnPlayersFailedToRespond()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnPlayersRefreshComplete()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnRulesRefreshComplete()
		System.Action _OnRulesRefreshedCompleted = this._OnRulesRefreshedCompleted

		if (_OnRulesRefreshedCompleted != 0)

		    _OnRulesRefreshedCompleted.Invoke()
		endif
        
		Steamworks.HServerQuery _ServerRulesHandle = this._ServerRulesHandle

		Steamworks.SteamMatchmakingServers.CancelServerQuery(_ServerRulesHandle) //(HServerQuery hServerQuery)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnRulesResponded(System.String pchRule, System.String pchValue)
		System.Action`2<System.String,System.String> _OnRulesResponded = this._OnRulesResponded

		if (_OnRulesResponded != 0)

		    _OnRulesResponded.Invoke(pchRule, pchValue) //(T1 arg1, T2 arg2)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnRulesFailedToRespond()
		System.Action _OnRulesFailedToRespond = this._OnRulesFailedToRespond

		if (_OnRulesFailedToRespond != 0)

		    _OnRulesFailedToRespond.Invoke()
		endif
        
		Steamworks.HServerQuery _ServerRulesHandle = this._ServerRulesHandle

		Steamworks.SteamMatchmakingServers.CancelServerQuery(_ServerRulesHandle) //(HServerQuery hServerQuery)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void .ctor()
		this.APP_ID = 1604030
		this.APP_ID_SERVER = 1829350
		System.Collections.Generic.Queue`1<ProjectM.Auth.SteamPlatformSystem/PingRequest> queue = new System.Collections.Generic.Queue`1<ProjectM.Auth.SteamPlatformSystem/PingRequest>()

		queue..ctor()
		this._QueuedPingRequests = queue
		Steamworks.HServerQuery invalid = Steamworks.HServerQuery.Invalid
		this._ServerRulesHandle = invalid
		Steamworks.HServerQuery invalid2 = Steamworks.HServerQuery.Invalid
		this._PingQuery = invalid2

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


