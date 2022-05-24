Type: SteamNetworkingClient


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkingClient
	System.Nullable`1<Steamworks.HSteamNetConnection> get_ConnectionID()
		System.Nullable`1<Steamworks.HSteamNetConnection> _ConnectionID = this._ConnectionID
		return _ConnectionID



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkingClient
	System.Void .ctor()

		base..ctor()
		Stunlock.Network.Steam.Wrapper.MessageHandler messageHandler = new Stunlock.Network.Steam.Wrapper.MessageHandler()
		ulong local3 = 0
		System.Int32 10 = 10

		messageHandler..ctor(local3, 10, 0x61A8) //(Boolean isForServerSocket, Int32 messageBufferAmount, Int32 bufferSize)
		this._MessageHandler = messageHandler



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkingClient
	System.Void StartConnectIP(System.String ip, System.UInt16 port)
		  = this.

		if ("Could not parse IP " != 0)
		      = this.

		    if ("Could not parse IP " != 0)

		        Steamworks.HSteamNetConnection value = .Value
		        System.UInt32 local7 = value.m_HSteamNetConnection

		        System.Boolean boolean = Steamworks.SteamNetworkingSockets.CloseConnection()
		        ulong local9 = 0
		        this._ConnectionID = local9
		    endif
            
		endif
        

		System.Boolean boolean2 = Stunlock.Network.IPUtility.TryParseStringToIp()

		if (boolean2 != False)
            goto INSN_18447352A
        endif

		System.String string = System.String.Concat("Could not parse IP ", ip, " to an uint") //(String str0, String str1, String str2)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_18447352A:
		ulong local15 = 0

		Steamworks.NativeMethods.SteamAPI_SteamNetworkingIPAddr_SetIPv4(local15, local3, port) //(SteamNetworkingIPAddr& self, UInt32 nIP, UInt16 nPort)

		Steamworks.HSteamNetConnection hSteamNetConnection = Steamworks.SteamNetworkingSockets.ConnectByIPAddress()
		System.UInt32 local21 = hSteamNetConnection.m_HSteamNetConnection

		..ctor(local21) //(T value)
		this._ConnectionID = local22
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkingClient
	System.Void StartConnectP2P(Steamworks.CSteamID serverId, System.Int32 steamVirtualPort)

		if (constant1 == 0)
		endif
        
		  = this.

		if ( == 0)
            goto INSN_18447365A
        endif
		  = this.

		if ( == 0)
            goto INSN_184473655
        endif

		Steamworks.HSteamNetConnection value = .Value
		System.UInt32 local6 = value.m_HSteamNetConnection

		System.Boolean boolean = Steamworks.SteamNetworkingSockets.CloseConnection()
		ulong local8 = 0
		this._ConnectionID = local8

		INSN_184473655:

		INSN_18447365A:
		ulong local9 = 0

		.SetSteamID(serverId) //(CSteamID steamID)

		Steamworks.HSteamNetConnection hSteamNetConnection = Steamworks.SteamNetworkingSockets.ConnectP2P()
		System.UInt32 local15 = hSteamNetConnection.m_HSteamNetConnection

		..ctor(local15) //(T value)
		this._ConnectionID = local16
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkingClient
	Steamworks.EResult SendMessage(Stunlock.Network.Steam.Wrapper.ByteArray bytes, System.Int32 length, System.Boolean reliable)

		if ( != 0)
		    Stunlock.Network.Steam.Wrapper.MessageHandler _MessageHandler = this._MessageHandler

		    Steamworks.HSteamNetConnection value = .Value
		    System.UInt32 local7 = value.m_HSteamNetConnection

		    Steamworks.EResult eResult = _MessageHandler.SendMessage()
		    return eResult
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkingClient
	System.Boolean GetNextMessage(Stunlock.Network.Steam.Wrapper.NetMessage& message)
		Stunlock.Network.Steam.Wrapper.MessageHandler _MessageHandler = this._MessageHandler

		System.Boolean nextMessage = _MessageHandler.GetNextMessage(message) //(NetMessage& message)
		return nextMessage
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkingClient
	System.Void RecycleMessage(Stunlock.Network.Steam.Wrapper.NetMessage message)
		  = message.
		Stunlock.Network.Steam.Wrapper.MessageHandler _MessageHandler = this._MessageHandler
		System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.ByteArray> _FreeByteArrays = _MessageHandler._FreeByteArrays

		_FreeByteArrays.Enqueue()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkingClient
	System.Void CloseConnection(Steamworks.ESteamNetConnectionEnd notifyRemoteReason, System.Boolean enableLinger, System.String debugMessage)
		System.Int32 local4 = notifyRemoteReason.value__

		if ( != 0)

		    Steamworks.HSteamNetConnection value = .Value
		    System.UInt32 local7 = value.m_HSteamNetConnection

		    System.Boolean boolean = Steamworks.SteamNetworkingSockets.CloseConnection()
		    ulong local9 = 0
		    this._ConnectionID = local9
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkingClient
	System.Void Dispose()
		ulong local1 = 0

		this.CloseConnection(1000, local1, "Disposing Client") //(ESteamNetConnectionEnd notifyRemoteReason, Boolean enableLinger, String debugMessage)
		Stunlock.Network.Steam.Wrapper.MessageHandler _MessageHandler = this._MessageHandler

		_MessageHandler.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkingClient
	System.Void PollNewMessages(System.Int32 maxMessageCount)

		if ( != 0)
		    Stunlock.Network.Steam.Wrapper.MessageHandler _MessageHandler = this._MessageHandler

		    Steamworks.HSteamNetConnection value = .Value
		    System.UInt32 local5 = value.m_HSteamNetConnection

		    System.Int32 int32 = _MessageHandler.ReadMessagesOnConnection()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkingClient
	System.Boolean TryGetNewConnectionUpdate(Steamworks.SteamNetConnectionStatusChangedCallback_t& connectionChange)

		if ( != 0)

		    Steamworks.HSteamNetConnection value = .Value
		    System.UInt32 local3 = value.m_HSteamNetConnection
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> _ClientConnectionUpdates = Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates

		    System.Boolean boolean = Stunlock.Network.Steam.Wrapper.SteamNetConnections.TryGetConnectionUpdate<Steamworks.HSteamNetConnection>()
		    return boolean
		endif
        
		System.Int32 120 = 120
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkingClient
	System.Boolean TryGetCurrentConnectionState(Steamworks.SteamNetConnectionStatusChangedCallback_t& connectionState)

		if ( != 0)

		    Steamworks.HSteamNetConnection value = .Value
		    System.UInt32 local3 = value.m_HSteamNetConnection
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamNetConnection,Steamworks.SteamNetConnectionStatusChangedCallback_t> _MostRecentUpdates = Stunlock.Network.Steam.Wrapper.SteamNetConnections._MostRecentUpdates

		    System.Boolean boolean = _MostRecentUpdates.TryGetValue()
		    return boolean
		endif
        
		ulong local7 = 0
		return local7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkingClient
	Stunlock.Network.Steam.Wrapper.QuickConnectionStatus GetQuickConnectionStatus()
		ulong local1 = 0

		if ("{il2cpp array field il2cppMethodInfo->}" != local1)

		    Steamworks.HSteamNetConnection value = .Value
		    System.UInt32 local3 = value.m_HSteamNetConnection
		    System.Boolean local4 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x23}" != local1
		else
		endif
        
		this. = 
		this._MessageHandler = 
		this._ConnectionID.has_value = 
		return this


