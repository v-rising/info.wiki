Type: SteamListenSocket


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamListenSocket
	System.Nullable`1<Steamworks.HSteamListenSocket> get_SocketID()
		System.Nullable`1<Steamworks.HSteamListenSocket> _SocketID = this._SocketID
		return _SocketID



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamListenSocket
	Stunlock.Network.Steam.Wrapper.SocketConfig get_SocketConfig()
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamListenSocket
	System.Void set_SocketConfig(Stunlock.Network.Steam.Wrapper.SocketConfig value)
		this.<SocketConfig>k__BackingField = constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamListenSocket
	System.Void .ctor()

		base..ctor()
		Stunlock.Network.Steam.Wrapper.SocketConfig none = Stunlock.Network.Steam.Wrapper.SocketConfig.None
		this.<SocketConfig>k__BackingField = none



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamListenSocket
	System.Void OpenSocket(Stunlock.Network.Steam.Wrapper.SocketConfig socketConfig)
		ulong local2 = 0

		if (constant4 != local2)
		    this.<SocketConfig>k__BackingField = constant5
		    Stunlock.Network.Steam.Wrapper.SocketConfig SocketConfig = this.<SocketConfig>k__BackingField

		    if (SocketConfig != 1)

		        if (SocketConfig != 2)

		            if (SocketConfig != 3)

		                if (SocketConfig == 4)

		                    Steamworks.HSteamListenSocket hSteamListenSocket = Steamworks.SteamGameServerNetworkingSockets.CreateListenSocketP2PFakeIP()
		                    System.UInt32 local9 = hSteamListenSocket.m_HSteamListenSocket

		                    SocketConfig..ctor(local9) //(T value)
		                    this._SocketID = hSteamListenSocket
		                endif
                        
		                return
		            endif
                    

		            Steamworks.HSteamListenSocket hSteamListenSocket2 = Steamworks.SteamGameServerNetworkingSockets.CreateListenSocketP2P()
		        endif
                

		        Steamworks.HSteamListenSocket hSteamListenSocket3 = Steamworks.SteamGameServerNetworkingSockets.CreateHostedDedicatedServerListenSocket()
		    endif
            

		    [instruction error - managed method being called is null]

		    Steamworks.HSteamListenSocket hSteamListenSocket4 = Steamworks.SteamGameServerNetworkingSockets.CreateListenSocketIP()
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor("Attempted to open a socket without a calid SocketConfig. SocketConfig.Type == None.") //(String message)



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamListenSocket
	Steamworks.EResult AcceptConnection(Steamworks.HSteamNetConnection connectionID)
		System.UInt32 local2 = connectionID.m_HSteamNetConnection

		Steamworks.EResult eResult = Steamworks.SteamGameServerNetworkingSockets.AcceptConnection()
		return eResult



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamListenSocket
	System.Void ShutdownSocket()

		if ( != 0)

		    Steamworks.HSteamListenSocket value = .Value

		    System.String string = .ToString()

		    System.String string2 = System.String.Concat("Closing Steam Socket: ", string) //(String str0, String str1)

		    UnityEngine.Debug.Log(string2) //(Object message)

		    Steamworks.HSteamListenSocket value2 = .Value
		    System.UInt32 local10 = value2.m_HSteamListenSocket

		    System.Boolean boolean = Steamworks.SteamGameServerNetworkingSockets.CloseListenSocket()

		    if (boolean == False)

		        Steamworks.HSteamListenSocket value3 = .Value

		        System.String string3 = .ToString()

		        System.String string4 = System.String.Concat("Socket Wasn't Closed Successfully! ", string3) //(String str0, String str1)

		        UnityEngine.Debug.LogWarning(string4) //(Object message)
		    else

		        Steamworks.HSteamListenSocket value4 = .Value

		        System.String string5 = .ToString()

		        System.String string6 = System.String.Concat("Socket Closed Successfully: ", string5) //(String str0, String str1)

		        UnityEngine.Debug.Log(string6) //(Object message)
		    endif
            
		    Stunlock.Network.Steam.Wrapper.SocketConfig none = Stunlock.Network.Steam.Wrapper.SocketConfig.None
		    this.<SocketConfig>k__BackingField = none
		    ulong local26 = 0
		    this._SocketID = local26
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamListenSocket
	System.Boolean CloseConnection(Steamworks.HSteamNetConnection connectionID, Steamworks.ESteamNetConnectionEnd notifyRemoteReason, System.Boolean enableLinger, System.String debugMessage)
		System.Int32 local5 = notifyRemoteReason.value__
		System.UInt32 local7 = connectionID.m_HSteamNetConnection

		System.Boolean boolean = Steamworks.SteamGameServerNetworkingSockets.CloseConnection()
		return boolean



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamListenSocket
	System.Void Dispose()

		this.ShutdownSocket()
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamListenSocket
	Stunlock.Network.Steam.Wrapper.QuickConnectionStatus GetQuickConnectionStatus(Stunlock.Network.Steam.Wrapper.SteamNetConnectionID connectionID)
		ulong local2 = 0
		System.Boolean local3 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x23}" != local2
		this. = 
		this._SocketID = 
		this.<SocketConfig>k__BackingField.ReadableIP = 
		return this


