Type: ServerSteamTransportLayer


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	Stunlock.Network.ServerTransportCallbacks get_Callbacks()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	System.Void set_Callbacks(Stunlock.Network.ServerTransportCallbacks value)
		this.<Callbacks>k__BackingField = constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	Stunlock.Network.SimulationData get_SimulatedLatency()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	System.Void set_SimulatedLatency(Stunlock.Network.SimulationData value)
		this.<SimulatedLatency>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	System.Int32 get_ConnectionsCount()
		System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> _ActiveConnections = this._ActiveConnections

		System.Int32 count = _ActiveConnections.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	Stunlock.Network.ServerTransportStats GetNetworkData()
		return constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	System.Void GetConnectAddress(Stunlock.Network.ConnectAddress& primary, Stunlock.Network.ConnectAddress& secondary)

		Stunlock.Network.ConnectAddress invalid = Stunlock.Network.ConnectAddress.Invalid
		  = invalid.
		System.Byte byte0028 = invalid.Address.bytes.byte0028
		primary.Protocol = constant6
		primary. = 
		primary.Address.bytes.byte0028 = byte0028

		Stunlock.Network.ConnectAddress invalid2 = Stunlock.Network.ConnectAddress.Invalid
		  = invalid2.
		System.Byte byte00282 = invalid2.Address.bytes.byte0028
		secondary.Protocol = constant7
		secondary. = 
		secondary.Address.bytes.byte0028 = byte00282

		if (this._SocketIPv4 != 0)

		    Stunlock.Network.ConnectAddress connectAddress = Stunlock.Network.ConnectAddress.CreateSteamIPv4()
		      = connectAddress.
		    System.Byte byte00283 = connectAddress.Address.bytes.byte0028
		    primary.Protocol = constant10
		    primary. = 
		    primary.Address.bytes.byte0028 = byte00283
		endif
        

		if (this._SocketSDR == 0)
            goto INSN_185D7733E
        endif

		Stunlock.Network.ConnectAddress connectAddress2 = Stunlock.Network.ConnectAddress.CreateSteamP2P()

		Stunlock.Network.ConnectAddress connectAddress3 = Stunlock.Network.ConnectAddress.CreateSteamIPv4()
		  = connectAddress3.
		System.Byte byte00284 = connectAddress3.Address.bytes.byte0028
		  = primary.
		System.Byte byte00285 = primary.Address.bytes.byte0028

		Stunlock.Network.ConnectAddress invalid3 = Stunlock.Network.ConnectAddress.Invalid
		  = invalid3.
		System.Byte byte00286 = invalid3.Address.bytes.byte0028

		System.Boolean boolean = Stunlock.Network.ConnectAddress.op_Equality()

		if (boolean != False)
            goto INSN_185D7732E
        endif
		secondary.Protocol = local21
		secondary. = local22
		secondary.Address.bytes.byte0028 = byte00284

		INSN_185D7732E:
		primary.Protocol = byte00284
		primary. = local22
		primary.Address.bytes.byte0028 = byte00284

		INSN_185D7733E:
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	System.Void .ctor(System.String publicIP, System.String bindAddress, System.UInt16 port, System.Boolean openSocketIPv4, System.Boolean openSocketP2P, Stunlock.Network.SimulationData simulationData)
		ulong local8 = 0
		System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> dictionary = new System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData>()

		dictionary..ctor()
		this._ActiveConnections = dictionary
		ulong local10 = 0

		base.FieldGetter(local10, bindAddress, port) //(String typeName, String fieldName, Object& val)

		UnityEngine.Debug.LogError("SteamNetworking Server API was not initialized when ServerSteamTransportLayer was spawned!") //(Object message)
		this.<SimulatedLatency>k__BackingField = 
		Stunlock.Network.Steam.Wrapper.MessageHandler messageHandler = new Stunlock.Network.Steam.Wrapper.MessageHandler()

		messageHandler..ctor(True, 50, 0x8000) //(Boolean isForServerSocket, Int32 messageBufferAmount, Int32 bufferSize)
		this._ServerMessages = messageHandler
		this._PublicIP = publicIP
		ulong local13 = 0
		this._Port = port

		Steamworks.CSteamID steamID = Steamworks.SteamGameServer.GetSteamID()
		this._ServerSteamID = steamID

		System.String string = .ToString()

		System.String string2 = System.String.Concat("Starting up ServerSteamTransportLayer. GameServer ID: ", string) //(String str0, String str1)

		UnityEngine.Debug.Log(string2) //(Object message)
		Stunlock.Network.Steam.Wrapper.SteamListenSocket steamListenSocket = new Stunlock.Network.Steam.Wrapper.SteamListenSocket()

		steamListenSocket..ctor()
		Stunlock.Network.Steam.Wrapper.SocketConfig none = Stunlock.Network.Steam.Wrapper.SocketConfig.None
		steamListenSocket.<SocketConfig>k__BackingField = none
		this._SocketIPv4 = steamListenSocket
		Stunlock.Network.Steam.Wrapper.SteamListenSocket _SocketIPv4 = this._SocketIPv4
		ulong local26 = 0

		[instruction error - managed method being called is null]

		if ("Could not parse IP " == 0)

		    System.Boolean boolean = Stunlock.Network.IPUtility.TryParseStringToIp(bindAddress, local26) //(String IP, UInt32& ip)

		    if (boolean == False)

		        System.String string3 = System.String.Concat("Could not parse IP ", bindAddress, " to an uint") //(String str0, String str1, String str2)

		        UnityEngine.Debug.LogError(string3) //(Object message)
		    endif
            

		    _SocketIPv4.OpenSocket()
		    Stunlock.Network.Steam.Wrapper.SteamListenSocket _SocketIPv42 = this._SocketIPv4
		    System.Nullable`1<Steamworks.HSteamListenSocket> _SocketID = _SocketIPv42._SocketID

		    if (_SocketID == 0)
                goto INSN_185D791E9
            endif

		    Steamworks.HSteamListenSocket value = _SocketIPv42.Value
		    System.UInt32 local37 = value.m_HSteamListenSocket
		    Steamworks.HSteamListenSocket invalid = Steamworks.HSteamListenSocket.Invalid

		    System.Boolean boolean2 = Steamworks.HSteamListenSocket.op_Inequality()

		    if (boolean2 == False)
                goto INSN_185D791E9
            endif
		    System.UInt16 _Port = this._Port

		    System.String string4 = System.String.Format("Opening SteamIPv4 socket on port: {0}. Socket: ", _Port) //(String format, Object arg0)
		    Stunlock.Network.Steam.Wrapper.SteamListenSocket _SocketIPv43 = this._SocketIPv4
		    System.Nullable`1<Steamworks.HSteamListenSocket> _SocketID2 = _SocketIPv43._SocketID

		    Steamworks.HSteamListenSocket value2 = _SocketID2.Value

		    System.String string5 = _SocketID2.ToString()

		    System.String string6 = System.String.Concat(string4, string5) //(String str0, String str1)

		    Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Info(string6) //(String message)
		    Stunlock.Network.Steam.Wrapper.SteamListenSocket steamListenSocket2 = new Stunlock.Network.Steam.Wrapper.SteamListenSocket()

		    steamListenSocket2..ctor()
		    Stunlock.Network.Steam.Wrapper.SocketConfig none2 = Stunlock.Network.Steam.Wrapper.SocketConfig.None
		    steamListenSocket2.<SocketConfig>k__BackingField = none2
		    this._SocketSDR = steamListenSocket2
		    ulong local57 = 0

		    Steamworks.SteamGameServerNetworkingSockets.GetFakeIP()

		    System.String string7 = Stunlock.Network.IPUtility.IpToString(local57) //(UInt32 unIP)
		    this._FakeIP = string7
		      = string7.
		    this._FakePort = string7

		    steamListenSocket2.OpenSocket()
		    System.Nullable`1<Steamworks.HSteamListenSocket> _SocketID3 = steamListenSocket2._SocketID

		    if (_SocketID3 == 0)
                goto INSN_185D792CB
            endif

		    Steamworks.HSteamListenSocket value3 = steamListenSocket2.Value
		    System.UInt32 local64 = value3.m_HSteamListenSocket
		    Steamworks.HSteamListenSocket invalid2 = Steamworks.HSteamListenSocket.Invalid

		    System.Boolean boolean3 = Steamworks.HSteamListenSocket.op_Inequality()

		    if (boolean3 == False)
                goto INSN_185D792CB
            endif

		    System.String string8 = System.String.Format("Opening SteamSDR socket on virtual port: {0}. Socket: ", boolean3) //(String format, Object arg0)

		    Steamworks.HSteamListenSocket value4 = .Value

		    System.String string9 = .ToString()

		    System.String string10 = System.String.Concat(string8, string9) //(String str0, String str1)

		    Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Info(string10) //(String message)
		    return

		    Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Error("Opening FakeIP socket failed.") //(String message)
		    System.Exception exception = new System.Exception()

		    exception..ctor("Opening FakeIP socket failed.") //(String message)

		    INSN_185D791E9:

		    System.String string11 = System.String.Format()

		    Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Error(string11) //(String message)

		    System.String string12 = System.String.Format("Opening SteamIPv4 socket on port: {0} failed.", local82) //(String format, Object arg0)
		    System.Exception exception2 = new System.Exception()

		    exception2..ctor(string12) //(String message)

		    INSN_185D792CB:

		    System.String string13 = System.String.Format()

		    Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Error(string13) //(String message)

		    System.String string14 = System.String.Format("Opening SteamSDR socket on virtual port: {0} failed.", local90) //(String format, Object arg0)
		    System.Exception exception3 = new System.Exception()

		    exception3..ctor(string14) //(String message)



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	Stunlock.Network.StunNetSendResult SendMessage(Stunlock.Network.NetConnectionId netConnectionId, Stunlock.Network.NetBufferOut& message, System.Boolean reliable)
		ulong local4 = 0

		System.Boolean boolean = this.TryGetSteamNetConnectionID(netConnectionId, local4) //(NetConnectionId netConnectionId, SteamNetConnectionId& steamId)

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> _ActiveConnections = this._ActiveConnections
		      = local4.
		    throw new System.NullReferenceException()

		    if (local8 != 0)

		        if (reliable == False)

		            System.Int32 lengthBytes = message.LengthBytes

		            System.Int32 lengthBytes2 = message.LengthBytes

		            System.String string = .ToString()

		            System.String string2 = System.String.Concat("ServerSteamTransport - Send message larger than MTU. Size = ", string) //(String str0, String str1)

		            Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Error(string2) //(String message)
		        endif
                

		        System.Int32 lengthBytes3 = message.LengthBytes

		        if (lengthBytes3 != 0)
                    goto INSN_185D77A1D
                endif

		        Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Error("ServerSteamTransport - Send message. Size = 0! Not accepted by SteamNetworking") //(String message)

		        INSN_185D77A1D:

		        System.Int32 lengthBytes4 = message.LengthBytes

		        if (lengthBytes4 <= )
                    goto INSN_185D77A32
                endif
		        this._NetworkStats._TempMaxBytesSentPerSecond = lengthBytes4

		        INSN_185D77A32:
		        Stunlock.Network.Steam.Wrapper.MessageHandler _ServerMessages = this._ServerMessages
		          = local4.

		        System.Int32 lengthBytes5 = message.LengthBytes

		        Steamworks.EResult eResult = _ServerMessages.SendMessage()

		        if (eResult == 1)
                    goto INSN_185D77B47
                endif

		        System.String string3 = eResult.ToString()
		        local29 = eResult

		        if (local4 == 0)
                    goto INSN_185D77B05
                endif

		        System.String string4 = local4.ToString()

		        INSN_185D77B05:

		        System.String string5 = System.String.Concat("ServerSteamTransport - Send message returned: ", string3, ", ToNetConnection: ", local4) //(String str0, String str1, String str2, String str3)

		        Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Warning(string5) //(String message)
		        System.Int64 local33 = 3
		        return local33

		        INSN_185D77B47:
		    endif
            
		    local4 += 16

		    System.String string6 = local4.ToString()

		    System.String string7 = System.String.Concat("ServerSteamTransportLayer.SendMessage() - Trying to send a message to a user '", string6, "' that is not registered as connected.") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogError(string7) //(Object message)
		endif
        

		UnityEngine.Debug.LogWarning("ServerSteamTransportLayer.SendMessage() - Attempted to send message to non-steam recipient.") //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	System.Void Update(System.Double timeNow)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		Stunlock.Network.Steam.Wrapper.SteamListenSocket _SocketIPv4 = this._SocketIPv4

		this.UpdateServer(_SocketIPv4) //(SteamListenSocket socket)
		Stunlock.Network.Steam.Wrapper.SteamListenSocket _SocketSDR = this._SocketSDR

		this.UpdateServer(_SocketSDR) //(SteamListenSocket socket)

		this.UpdateStatistics(timeNow) //(Double timeNow)
		System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> _ActiveConnections = this._ActiveConnections

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current
		System.Int32 getEnumeratorRetType = enumerator.getEnumeratorRetType

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    Stunlock.Network.Steam.Wrapper.MessageHandler _ServerMessages = this._ServerMessages
		    System.Int32 10 = 10

		    System.Int32 int32 = _ServerMessages.ReadMessagesOnConnection()
		endif
        

		.Dispose()

		if (local18 != 0)
            goto INSN_185D78998
        endif

		.ProcessNewMessages()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_185D78998:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	System.Void UpdateStatistics(System.Double timeNow)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 _TotalSentMessages = this._NetworkStats._TotalSentMessages
		this._NetworkStats.Stats.MessagesSentPerSecond = _TotalSentMessages
		System.Int32 _TotalReceivedMessages = this._NetworkStats._TotalReceivedMessages
		this._NetworkStats.Stats.MessagesReceivedPerSecond = _TotalReceivedMessages
		System.Int32 _TotalSentMessages2 = this._NetworkStats._TotalSentMessages
		this._NetworkStats.LastSecondSentMessages = _TotalSentMessages2
		System.Int32 _TotalReceivedMessages2 = this._NetworkStats._TotalReceivedMessages
		this._NetworkStats.LastSecondReceivedMessages = _TotalReceivedMessages2
		System.Int32 _TempMaxBytesSentPerSecond = this._NetworkStats._TempMaxBytesSentPerSecond
		this._NetworkStats.Stats.MessagesMaxBytesSentPerSecond = _TempMaxBytesSentPerSecond
		this._NetworkStats._TempMaxBytesSentPerSecond = local3
		System.Int32 _TempMaxBytesReceivedPerSecond = this._NetworkStats._TempMaxBytesReceivedPerSecond
		this._NetworkStats.Stats.MessagesMaxBytesReceivedPerSecond = _TempMaxBytesReceivedPerSecond
		this._NetworkStats._TempMaxBytesReceivedPerSecond = local3
		ulong local10 = 0
		ulong local11 = 0
		ulong local12 = 0
		ulong local13 = 0
		System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> _ActiveConnections = this._ActiveConnections

		System.Collections.Generic.Dictionary`2/ValueCollection<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> values = _ActiveConnections.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		TValue currentValue = enumerator.currentValue

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> enumerator2 = .GetEnumerator()
		endif
        

		.Dispose()

		if (local23 != 0)
            goto INSN_185D787DB
        endif
		this._NetworkStats.Stats.BytesSentPerSecond = local3
		this._NetworkStats.Stats.BytesReceivedPerSecond = local3
		this._NetworkStats.Stats.PacketsSentPerSecond = local3
		this._NetworkStats.Stats.PacketsReceivedPerSecond = local3
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_185D787DB:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	System.Void UpdateServer(Stunlock.Network.Steam.Wrapper.SteamListenSocket socket)
		System.Int32 120 = 120
		ulong local3 = 0
		ulong local4 = 0

		if (socket != 0)
		    System.Nullable`1<Steamworks.HSteamListenSocket> _SocketID = socket._SocketID

		    if (_SocketID != 0)
		        System.Nullable`1<Steamworks.HSteamListenSocket> _SocketID2 = socket._SocketID

		        Steamworks.HSteamListenSocket value = .Value
		        System.UInt32 local8 = value.m_HSteamListenSocket
		        Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamListenSocket,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> _SocketConnectionUpdates = Stunlock.Network.Steam.Wrapper.SteamNetConnections._SocketConnectionUpdates

		        System.Boolean boolean = Stunlock.Network.Steam.Wrapper.SteamNetConnections.TryGetConnectionUpdate<Steamworks.HSteamListenSocket>()

		        if (boolean != False)

		            [instruction error - managed method being called is null]

		            System.String string = local12.ToString()
		            local14 = local12

		            System.String string2 = System.String.Concat()

		            UnityEngine.Debug.Log(string2) //(Object message)

		            if (Debug != 1)

		                if (Debug != 5)

		                    if (Debug != 4)

		                        if (Debug == 3)
		                            System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> _ActiveConnections = this._ActiveConnections

		                            System.Boolean boolean2 = _ActiveConnections.TryGetValue()

		                            if (boolean2 != False)
                                        goto INSN_185D782E5
                                    endif

		                            System.String string3 = System.String.Format("OnConnected - ActiveConnections didn't contain steamId: {0}", boolean2) //(String format, Object arg0)

		                            Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Error(string3) //(String message)

		                            INSN_185D782E5:
		                            System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> _ActiveConnections2 = this._ActiveConnections

		                            _ActiveConnections2.set_Item()

		                            [instruction error - managed method being called is null]
		                        endif
                                
		                        System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> _ActiveConnections3 = this._ActiveConnections

		                        System.Boolean boolean3 = _ActiveConnections3.TryGetValue()

		                        if (boolean3 != False)
                                    goto INSN_185D783E6
                                endif

		                        System.String string4 = System.String.Format("OnTimeout - ActiveConnections didn't contain steamId: {0}", boolean3) //(String format, Object arg0)

		                        UnityEngine.Debug.LogError(string4) //(Object message)

		                        INSN_185D783E6:

		                        System.String string5 = local31.ToString()
		                        local33 = local31

		                        this.CloseConnection()
		                    endif
                            
		                    Stunlock.Network.Steam.SteamNetConnectionId steamNetConnectionId = new Stunlock.Network.Steam.SteamNetConnectionId()

		                    steamNetConnectionId..ctor()
		                    steamNetConnectionId.ID = local8
		                    System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> _ActiveConnections4 = this._ActiveConnections

		                    _ActiveConnections4.set_Item()

		                    Steamworks.EResult eResult = Steamworks.SteamGameServerNetworkingSockets.AcceptConnection()
		                endif
                        
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	System.Void ProcessNewMessages()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		Stunlock.Network.Steam.Wrapper.MessageHandler _ServerMessages = this._ServerMessages
		System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.NetMessage> _NewMessages = _ServerMessages._NewMessages

		if ( != 0)

		    T t = .Dequeue()
		      = .
		      = .
		    System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> _ActiveConnections = this._ActiveConnections

		    System.Boolean boolean = _ActiveConnections.TryGetValue()

		    if (boolean != False)

		        ..ctor()

		        if (local6 > )
		            this._NetworkStats._TempMaxBytesReceivedPerSecond = local6
		        endif
                
		        Stunlock.Network.ServerTransportCallbacks Callbacks = this.<Callbacks>k__BackingField

		        [instruction error - managed method being called is null]
		    endif
            

		    System.String string = .ToString()

		    System.String string2 = System.String.Concat("{ConnectionID: ", string, "}") //(String str0, String str1, String str2)

		    if (_ServerMessages == 0)
                goto INSN_185D777D7
            endif

		    System.String string3 = _ServerMessages.ToString()

		    INSN_185D777D7:
		    ulong local21 = 0

		    System.String string4 = System.String.Concat("ServerSteamTransport - OnDataReceived Exception for Connection ", string2, ", Exception ", local21) //(String str0, String str1, String str2, String str3)

		    Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Error(string4) //(String message)
		    System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.ByteArray> _FreeByteArrays = _ServerMessages._FreeByteArrays

		    _FreeByteArrays.Enqueue()
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	System.Void Shutdown(Stunlock.Network.ConnectionStatusChangeReason reason)
		. = 18446744073709551614
		ulong local2 = 0

		UnityEngine.Debug.Log("Shutdown ServerSteamTransportLayer") //(Object message)
		System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> _ActiveConnections = this._ActiveConnections

		System.Collections.Generic.Dictionary`2/ValueCollection<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> values = _ActiveConnections.Values

		Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData[] connectionDataArray = System.Linq.Enumerable.ToArray<Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData>(values) //(IEnumerable`1 source)
		System.Int32 length = connectionDataArray.Length

		if (local2 < length)
		    System.Int32 0 = 0
		    Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData connectionData = connectionDataArray[]

		    this.CloseConnection(connectionData, reason, True, local9) //(ConnectionData connectionData, ConnectionStatusChangeReason notifyRemoteReason, Boolean enableLinger, String debugMessage)
		    local2 += 1
		endif
        

		while (local2 < 100)
		    ulong local10 = 0

		    Steamworks.GameServer.RunCallbacks()
		    System.Int32 10 = 10

		    System.Threading.Thread.Sleep(10) //(Int32 millisecondsTimeout)
		    local2 += 1
		endwhile
        

		UnityEngine.Debug.LogException(local2) //(Exception exception)

		local2.Clear()

		if (local2 == 0)
            goto INSN_185D77E32
        endif

		local2.ShutdownSocket()

		INSN_185D77E32:

		if (local2 == 0)
            goto INSN_185D77E45
        endif

		local2.ShutdownSocket()

		INSN_185D77E45:

		local2.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	System.Void CloseConnection(Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData connectionData, Stunlock.Network.ConnectionStatusChangeReason notifyRemoteReason, System.Boolean enableLinger, System.String debugMessage)

		System.Boolean boolean = Steamworks.SteamGameServerNetworkingSockets.CloseConnection()
		System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> _ActiveConnections = this._ActiveConnections
		  = boolean.

		System.Boolean boolean2 = _ActiveConnections.Remove()

		if ( != 0)

		    .Invoke()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	System.Void Disconnect(Stunlock.Network.NetConnectionId netConnectionId, Stunlock.Network.ConnectionStatusChangeReason reason, System.String extraMessage)
		ulong local4 = 0

		System.Boolean boolean = this.TryGetSteamNetConnectionID()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> _ActiveConnections = this._ActiveConnections
		      = local5.

		    System.Boolean boolean2 = _ActiveConnections.TryGetValue()

		    if (boolean2 != False)
                goto INSN_185D7711F
            endif
		      = local5.

		    System.String string = System.String.Format("Disconnect - ActiveConnections didn't contain steamId: {0}", local5) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		return

		INSN_185D7711F:

		this.CloseConnection(local4, reason, True, extraMessage) //(ConnectionData connectionData, ConnectionStatusChangeReason notifyRemoteReason, Boolean enableLinger, String debugMessage)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	System.Single GetLatency(Stunlock.Network.NetConnectionId netConnectionId)
		ulong local2 = 0

		System.Boolean boolean = this.TryGetSteamNetConnectionID()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> _ActiveConnections = this._ActiveConnections
		      = local3.

		    System.Boolean boolean2 = _ActiveConnections.TryGetValue()

		    if (boolean2 != False)
		          = local3.

		        Stunlock.Network.Steam.Wrapper.QuickConnectionStatus quickConnectionStatus = .GetQuickConnectionStatus(local2) //(SteamNetConnectionID connectionID)
		        System.Single local10 =  / 1000
		        return local10
		    endif
            
		    ulong local11 = 0
		    return local11
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	System.Boolean IsConnected(Stunlock.Network.NetConnectionId netConnectionId)
		ulong local2 = 0

		System.Boolean boolean = this.TryGetSteamNetConnectionID()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData> _ActiveConnections = this._ActiveConnections
		      = local3.

		    System.Boolean boolean2 = _ActiveConnections.TryGetValue()
		    return boolean2
		endif
        
		ulong local8 = 0
		return local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerSteamTransportLayer
	System.Boolean TryGetSteamNetConnectionID(Stunlock.Network.NetConnectionId netConnectionId, Stunlock.Network.Steam.SteamNetConnectionId& steamId)
		ulong local3 = 0

		if (netConnectionId != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local4 = 0

		    if (netConnectionId != 0)
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( == SteamNetConnectionId)
		        else
		            ulong local5 = 0
		        endif
                

		        if (netConnectionId == 0)
                    goto INSN_185D77FC9
                endif
		        steamId. = netConnectionId
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local6 = 0

		        if (netConnectionId == 0)
                    goto INSN_185D77FBD
                endif
		        return True
		    endif
            
		    steamId. = local3
		    ulong local7 = 0
		    return local7

		    INSN_185D77FBD:

		    INSN_185D77FC9:


