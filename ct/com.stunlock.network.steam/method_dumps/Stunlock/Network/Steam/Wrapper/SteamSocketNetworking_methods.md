Type: SteamSocketNetworking


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworking
	static System.Boolean get_HasBegunInitializing()
		return SteamSocketNetworking



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworking
	static System.Boolean get_IsInitialized()
		ulong local0 = 0
		return local0
		System.Boolean local1 = "{il2cpp field on {'constant8' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StaticFieldsPtr)}, offset 0x4}" == 0
		return local1



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworking
	static System.Boolean HasInitializeFinished(System.Boolean& initializeSuccess)
		System.Boolean _InitializeSuccess = Stunlock.Network.Steam.Wrapper.SteamSocketNetworking._InitializeSuccess
		initializeSuccess.m_value = _InitializeSuccess
		return True
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworking
	static System.Void BeginInitialize(Stunlock.Network.Steam.Wrapper.SteamSocketNetworking/Config config)

		..ctor()
		ulong local3 = 0
		System.Boolean local4 = constant19 != local3
		local4 += 1
		Stunlock.Network.Steam.Wrapper.SteamSocketNetworking._Config = constant16
		. = 0
		Stunlock.Network.Steam.Wrapper.SteamSocketNetworking._CurrentAuthType = local4

		if (constant25 != 0)

		    if (constant27 == 0)

		        Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Warning("SteamNetworking - Trying to Initialize SteamAPI while not using SteamAuth. This will likely result in a failure on the server side.") //(String message)
		    endif
            

		    if (constant30 == 0)
                goto INSN_185D7E75C
            endif
		    ulong local10 = 0

		    Steamworks.SteamGameServerNetworkingUtils.InitRelayNetworkAccess()
		    System.Boolean local11 = "{il2cpp field on {'constant33' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StaticFieldsPtr)}, offset 0x0}" == 2
		    Stunlock.Network.Steam.Wrapper.SteamSocketNetworking._OngoingInitialization = local11

		    INSN_185D7E75C:

		    if (constant36 == 0)
                goto INSN_185D7E77F
            endif

		    if (constant38 == 0)
                goto INSN_185D7E77F
            endif
		    ulong local14 = 0

		    Steamworks.SteamNetworkingUtils.InitRelayNetworkAccess()

		    INSN_185D7E77F:
		    ulong local16 = 0
		    System.Boolean local17 = constant40 == local16

		    if (config.UseClientAPI != False)
                goto INSN_185D7E79D
            endif

		    if (config.UseServerAPI == False)
                goto INSN_185D7E805
            endif

		    INSN_185D7E79D:
		    local4 = local17

		    INSN_185D7E805:
		    System.Int32 estimatedActiveConnectionCount = config.NetConnectionBufferConfig.EstimatedActiveConnectionCount
		    System.Boolean local19 = constant51 == 0

		    Stunlock.Network.Steam.Wrapper.SteamNetConnections.Initialize()
		    . = 1
		    return

		    System.String string = .ToString()

		    System.String string2 = System.String.Concat("SteamNetworking.Initialize(): Failed to initialize SteamNetworkingConfig.IP_Allow_Without_Auth as ", string) //(String str0, String str1)

		    Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Error(string2) //(String message)
		    . = 0

		    UnityEngine.Debug.LogError("SteamNetworking - Already Initialized Steam Networking API.") //(Object message)
		    return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworking
	static System.Void Update(System.Boolean runSteamworksCallbacks, System.Boolean updateNetConnections)
		ulong local3 = 0

		if (runSteamworksCallbacks != False)
		     += 8

		    T value = .Value
		      = .

		    if (value != 0)
		        ulong local5 = 0

		        Steamworks.SteamAPI.RunCallbacks()
		    endif
            
		     += 8

		    T value2 = .Value
		      = .

		    if (value2 == 0)
                goto INSN_185D7EC8F
            endif
		    ulong local7 = 0

		    Steamworks.GameServer.RunCallbacks()
		endif
        

		if (updateNetConnections == False)
            goto INSN_185D7ED69
        endif
		 += 8

		T value3 = .Value
		  = .

		if (value3 != 0)
            goto INSN_185D7ED69
        endif
		ulong local9 = 0

		Stunlock.Network.Steam.Wrapper.SteamNetConnections.DoUpdate()

		UnityEngine.Debug.LogError("SteamNetworking - SteamNetConnections.Update: Trying to update when it's initialized as automatically updated. Preventing.") //(Object message)

		INSN_185D7ED69:
		 += 8

		T value4 = .Value
		  = .

		if (value4 == 0)
            goto INSN_185D7EF08
        endif
		ulong local12 = 0

		System.Boolean boolean = Steamworks.SteamGameServer.BLoggedOn()

		if (boolean != False)
            goto INSN_185D7EE17
        endif

		INSN_185D7EE17:
		ulong local14 = 0

		Steamworks.CSteamID steamID = Steamworks.SteamGameServer.GetSteamID()
		 += 8

		T value5 = local14.Value
		  = .

		if (value5 == 0)
            goto INSN_185D7EE71
        endif
		ulong local18 = 0

		Steamworks.SteamGameServerNetworkingSockets.GetFakeIP()

		if ( != 1)
            goto INSN_185D7EF08
        endif

		INSN_185D7EE71:

		[instruction error - managed method being called is null]

		System.String string = System.String.Concat()

		Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Info(string) //(String message)

		string..ctor(steamID) //(T value)
		. = SteamSocketNetworking
		System.Boolean _InitializeSuccess = Stunlock.Network.Steam.Wrapper.SteamSocketNetworking._InitializeSuccess
		System.Boolean local25 = _InitializeSuccess != False
		Stunlock.Network.Steam.Wrapper.SteamSocketNetworking._InitializeSuccess = local25
		. = 0

		INSN_185D7EF08:
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworking
	static System.Boolean TryGetGameServerSteamID(Steamworks.CSteamID& steamID)
		ulong local1 = 0

		System.Boolean boolean = Steamworks.SteamGameServer.BLoggedOn()

		if (boolean == False)
		    Steamworks.CSteamID cSteamID = Steamworks.CSteamID.Nil
		    ulong local4 = 0
		    steamID.m_SteamID = cSteamID
		    return local4
		endif
        
		ulong local5 = 0

		Steamworks.CSteamID steamID = Steamworks.SteamGameServer.GetSteamID()
		steamID.m_SteamID = steamID
		return True



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworking
	static System.Boolean TryGetFakeIP(Steamworks.SteamNetworkingFakeIPResult_t& fakeIp)
		ulong local1 = 0

		Steamworks.SteamGameServerNetworkingSockets.GetFakeIP(local1, fakeIp) //(Int32 idxFirstPort, SteamNetworkingFakeIPResult_t& pInfo)
		System.Boolean local3 = constant1 == 1
		return local3



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworking
	static System.Void Shutdown()
		. = 0
		Steamworks.Callback`1<Steamworks.SteamNetConnectionStatusChangedCallback_t> _ClientConnectionStatusChangedCallback = Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionStatusChangedCallback

		_ClientConnectionStatusChangedCallback.Dispose()
		Steamworks.Callback`1<Steamworks.SteamNetConnectionStatusChangedCallback_t> _ServerConnectionStatusChangedCallback = Stunlock.Network.Steam.Wrapper.SteamNetConnections._ServerConnectionStatusChangedCallback

		_ServerConnectionStatusChangedCallback.Dispose()
		. = 1
		System.Threading.Thread _PollingThread = Stunlock.Network.Steam.Wrapper.SteamNetConnections._PollingThread

		System.Boolean isAlive = _PollingThread.IsAlive

		if (isAlive != False)
		    ulong local6 = 0

		    System.Threading.Thread.Sleep(local6) //(Int32 millisecondsTimeout)
		    System.Threading.Thread _PollingThread2 = Stunlock.Network.Steam.Wrapper.SteamNetConnections._PollingThread
		endif
        
		. = 0
		return
		throw new System.NullReferenceException()


