Type: ClientSteamTransportLayer


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	Stunlock.Network.ClientTransportCallbacks get_Callbacks()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	System.Void set_Callbacks(Stunlock.Network.ClientTransportCallbacks value)
		this.<Callbacks>k__BackingField = constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	Stunlock.Network.ClientConnectData get_ConnectionData()
		this. = 
		this._SimulationData = 
		this._NetClient = 
		this. = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	Stunlock.Network.SimulationData get_SimulatedLatency()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	System.Void set_SimulatedLatency(Stunlock.Network.SimulationData value)
		this._SimulationData = constant1
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	System.Void .ctor(System.Int32 bufferSize, Stunlock.Network.SimulationData simulationData)

		base..ctor()

		UnityEngine.Debug.LogError("SteamNetworking Client API was not initialized when ClientSteamTransportLayer was spawned!") //(Object message)
		this._BufferSize = bufferSize
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient steamNetworkingClient = new Stunlock.Network.Steam.Wrapper.SteamNetworkingClient()

		steamNetworkingClient..ctor()
		Stunlock.Network.Steam.Wrapper.MessageHandler messageHandler = new Stunlock.Network.Steam.Wrapper.MessageHandler()
		ulong local8 = 0
		System.Int64 local10 = 0x61A8
		System.Int32 10 = 10

		messageHandler..ctor(local8, 10, local10) //(Boolean isForServerSocket, Int32 messageBufferAmount, Int32 bufferSize)
		steamNetworkingClient._MessageHandler = messageHandler
		this._NetClient = steamNetworkingClient
		System.Func`1<Unity.Collections.NativeArray`1<System.Byte>> func = new System.Func`1<Unity.Collections.NativeArray`1<System.Byte>>()

		func..ctor(this, {'<.ctor>b__23_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Action`1<Unity.Collections.NativeArray`1<System.Byte>> <>9__23_1 = Stunlock.Network.Steam.ClientSteamTransportLayer/<>c.<>9__23_1

		if (<>9__23_1 == 0)
		    Stunlock.Network.Steam.ClientSteamTransportLayer/<>c <>c = Stunlock.Network.Steam.ClientSteamTransportLayer/<>c.<>9
		    System.Action`1<Unity.Collections.NativeArray`1<System.Byte>> action = new System.Action`1<Unity.Collections.NativeArray`1<System.Byte>>()

		    action..ctor(<>c, {'<.ctor>b__23_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    Stunlock.Network.Steam.ClientSteamTransportLayer/<>c.<>9 = action
		endif
        
		ulong local15 = 0
		System.Int64 local16 = 10

		..ctor(local16, func, <>9__23_1) //(Int32 capacity, Func`1 newObj, Action`1 clearObj)
		this._BufferPool = local15
		this._SimulationData = constant64
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	Stunlock.Network.ClientTransportStats GetNetworkData()
		return constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	Steamworks.ESteamNetworkingConnectionState GetConnectionState()
		System.Int32 120 = 120
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient = this._NetClient

		System.Boolean boolean = _NetClient.TryGetCurrentConnectionState()
		return constant6
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	System.Single GetLatency()
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient = this._NetClient

		Stunlock.Network.Steam.Wrapper.QuickConnectionStatus quickConnectionStatus = .GetQuickConnectionStatus()
		System.Single local4 =  / 1000
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	System.String GetServerIP()
		System.Int32 120 = 120
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient = this._NetClient

		System.Boolean boolean = _NetClient.TryGetCurrentConnectionState()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (this._CachedServerIP != boolean)

		        System.String string = Stunlock.Network.IPUtility.IpToString(boolean) //(UInt32 unIP)
		        this._CachedServerIP = boolean
		    endif
            
		    System.String iP_String = this._CachedServerIP.IP_String
		    return iP_String
		endif
        
		return "0.0.0.0"
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	Stunlock.Network.StunNetSendResult SendMessage(Stunlock.Network.NetBufferOut& message, System.Boolean reliable)
		System.Int32 _TempLargestMessageSizeSentPerSecond = this._TempLargestMessageSizeSentPerSecond

		System.Int32 lengthBytes = message.LengthBytes

		System.Int32 int32 = System.Math.Max(_TempLargestMessageSizeSentPerSecond, lengthBytes) //(Int32 val1, Int32 val2)
		this._TempLargestMessageSizeSentPerSecond = int32

		if (reliable == False)

		    System.Int32 lengthBytes2 = message.LengthBytes

		    System.Int32 lengthBytes3 = message.LengthBytes

		    System.String string = .ToString()

		    System.String string2 = System.String.Concat("Send message larger than MTU. Size = ", string) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		endif
        
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient = this._NetClient

		System.Int32 lengthBytes4 = message.LengthBytes
		_TempLargestMessageSizeSentPerSecond = lengthBytes4

		if ( == 0)
            goto INSN_18446AA78
        endif
		Stunlock.Network.Steam.Wrapper.MessageHandler _MessageHandler = _NetClient._MessageHandler

		Steamworks.HSteamNetConnection value = .Value
		System.UInt32 local25 = value.m_HSteamNetConnection

		Steamworks.EResult eResult = _MessageHandler.SendMessage()

		INSN_18446AA78:

		if (3 != 1)
            goto INSN_18446AAA4
        endif
		return 3

		INSN_18446AAA4:

		System.String string3 = local29.ToString()
		local32 = local29

		System.String string4 = System.String.Concat("Send message returned: ", string3) //(String str0, String str1)

		UnityEngine.Debug.LogWarning(string4) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	System.Void Connect(Stunlock.Network.ClientConnectData connectData)
		  = connectData.
		this._LastConnectData = constant13
		  = connectData.
		this. = 
		System.UInt64 platformId = connectData.PlatformId
		this. = constant13
		System.String password = connectData.Password
		this._LastConnectData.PlatformId = platformId
		this._LastConnectData.Password = password
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient = this._NetClient
		ulong local7 = 0
		this._TotalMessagesSent = local7

		Stunlock.Network.Steam.Wrapper.QuickConnectionStatus quickConnectionStatus = .GetQuickConnectionStatus()

		System.String string = quickConnectionStatus.ToString()
		local13 = quickConnectionStatus
		connectData.ConnectAddress = local13
		local14 = quickConnectionStatus
		connectData. = local14
		local15 = quickConnectionStatus
		connectData. = local15
		local16 = quickConnectionStatus
		connectData.PlatformId = local16
		local17 = quickConnectionStatus
		connectData.Password = local17
		local18 = quickConnectionStatus
		  = local18.
		local19 = quickConnectionStatus

		System.String string2 = System.String.Concat()

		UnityEngine.Debug.Log(string2) //(Object message)
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient2 = this._NetClient
		System.Nullable`1<Steamworks.HSteamNetConnection> _ConnectionID = _NetClient2._ConnectionID

		if (_ConnectionID != 0)
		    ulong local24 = 0

		    _NetClient2.CloseConnection(1000, local24, "New Connect") //(ESteamNetConnectionEnd notifyRemoteReason, Boolean enableLinger, String debugMessage)
		endif
        
		  = connectData.
		  = connectData.
		System.UInt64 platformId2 = connectData.PlatformId
		System.String password2 = connectData.Password

		if (constant37 == 2)
            goto INSN_184469B1D
        endif
		  = connectData.
		  = connectData.
		System.UInt64 platformId3 = connectData.PlatformId

		if (constant37 != 4)
            goto INSN_184469D3B
        endif

		System.String string3 = connectData.ToString()

		System.String string4 = System.String.Concat("Connecting via P2P - ConnectAddress ", string3) //(String str0, String str1)

		UnityEngine.Debug.Log(string4) //(Object message)
		  = connectData.
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient3 = this._NetClient

		if (constant46 != local7)
            goto INSN_184469A39
        endif

		INSN_184469A39:
		  = _NetClient3.

		if ("Restarting Client" == 0)
            goto INSN_184469AA5
        endif
		  = _NetClient3.

		if ("Restarting Client" == 0)
            goto INSN_184469AA5
        endif

		Steamworks.HSteamNetConnection value = .Value
		System.UInt32 local37 = value.m_HSteamNetConnection

		System.Boolean boolean = Steamworks.SteamNetworkingSockets.CloseConnection()
		ulong local39 = 0
		_NetClient3._ConnectionID = local39

		INSN_184469AA5:
		ulong local40 = 0

		.SetSteamID()

		Steamworks.HSteamNetConnection hSteamNetConnection = Steamworks.SteamNetworkingSockets.ConnectP2P()
		System.UInt32 local46 = hSteamNetConnection.m_HSteamNetConnection

		..ctor(local46) //(T value)
		_NetClient3._ConnectionID = hSteamNetConnection
		return

		INSN_184469B1D:

		System.String string5 = _NetClient3.ToString()

		System.String string6 = System.String.Concat("Connecting via SteamIPv4 - ConnectAddress ", string5) //(String str0, String str1)

		UnityEngine.Debug.Log(string6) //(Object message)
		Stunlock.Network.Steam.Wrapper.MessageHandler _MessageHandler = _NetClient3._MessageHandler

		System.String string7 = string6.ToString()
		System.Boolean has_value = _NetClient3._ConnectionID.has_value

		if ("Could not parse IP " == 0)
            goto INSN_184469C6B
        endif

		if ("Could not parse IP " == 0)
            goto INSN_184469C6B
        endif

		Steamworks.HSteamNetConnection value2 = .Value
		System.UInt32 local59 = value2.m_HSteamNetConnection

		System.Boolean boolean2 = Steamworks.SteamNetworkingSockets.CloseConnection()

		INSN_184469C6B:

		System.Boolean boolean3 = Stunlock.Network.IPUtility.TryParseStringToIp()

		if (boolean3 != False)
            goto INSN_184469CDE
        endif

		System.String string8 = System.String.Concat("Could not parse IP ", string7, " to an uint") //(String str0, String str1, String str2)

		UnityEngine.Debug.LogError(string8) //(Object message)

		INSN_184469CDE:
		ulong local67 = 0

		[instruction error - managed method being called is null]

		Steamworks.HSteamNetConnection hSteamNetConnection2 = Steamworks.SteamNetworkingSockets.ConnectByIPAddress()
		System.UInt32 local73 = hSteamNetConnection2.m_HSteamNetConnection

		..ctor(local73) //(T value)
		throw new System.NullReferenceException()

		INSN_184469D3B:

		System.String string9 = .ToString()

		System.String string10 = System.String.Concat("ClientSteamTransportLayer: Invalid Protocol for ConnectAddress ", string9) //(String str0, String str1)
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(string10) //(String message)



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	System.Void Disconnect(Stunlock.Network.ConnectionStatusChangeReason endReason)
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient = this._NetClient

		Stunlock.Network.Steam.Wrapper.QuickConnectionStatus quickConnectionStatus = .GetQuickConnectionStatus()

		System.String string = System.String.Format("ClientSteamTransport.Disconnect - ConnectionState = {0}, Reason: {1}", quickConnectionStatus, quickConnectionStatus) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string) //(Object message)
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient2 = this._NetClient

		_NetClient2.CloseConnection()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	System.Void Update(System.Double timeNow)
		. = 18446744073709551614
		System.Int32 120 = 120
		ulong local3 = 0
		ulong local4 = 0

		.UpdateStatistics(timeNow) //(Double timeNow)

		if (local4 == 0)

		    if (local7 != 0)
		        System.UInt32 local8 = local7 - 1
		    endif
            

		    Steamworks.HSteamNetConnection value = .Value
		    System.UInt32 local10 = value.m_HSteamNetConnection
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> _ClientConnectionUpdates = Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates

		    System.Boolean boolean = Stunlock.Network.Steam.Wrapper.SteamNetConnections.TryGetConnectionUpdate<Steamworks.HSteamNetConnection>()

		    if (boolean == False)
                goto INSN_18446B3BC
            endif

		    .OnStatusChanged()
		    local7 += 1

		    if (local4 != 0)
                goto INSN_18446B6E5
            endif

		    if (local7 == 0)
                goto INSN_18446B3BC
            endif
		    System.UInt32 local22 = local7 - 1

		    if ( != 47)
                goto INSN_18446B3BC
            endif
		    System.Int32 120 = 120

		    INSN_18446B3BC:
		    local7 += 1

		    if (local4 != 0)
                goto INSN_18446B6F5
            endif

		    if (local7 == 0)
                goto INSN_18446B416
            endif
		    System.UInt32 local25 = local7 - 1

		    if ( != 47)
                goto INSN_18446B404
            endif

		    INSN_18446B404:
		    System.UInt32 local26 = local25 - 1
		    local25 = local26
		    if ( == 112) local25 = local26

		    INSN_18446B416:
		      = local10.

		    Steamworks.HSteamNetConnection value2 = .Value
		    System.Int32 10 = 10
		    System.UInt32 local29 = value2.m_HSteamNetConnection

		    System.Int32 int32 = local10.ReadMessagesOnConnection()
		    local25 += 1

		    if (local4 != 0)
                goto INSN_18446B70B
            endif

		    if (local25 == 0)
                goto INSN_18446B4CC
            endif
		    System.UInt32 local32 = local25 - 1
		    local25 = local32
		    if ( == 152) local25 = local32

		    INSN_18446B4CC:
		      = local25.

		    System.Boolean nextMessage = local32.GetNextMessage(local3) //(NetMessage& message)

		    if (nextMessage == False)
                goto INSN_18446B6A2
            endif

		    .OnDataReceived(local3) //(NetMessage message)
		    local25 += 1

		    if (local4 != 0)
                goto INSN_18446B716
            endif

		    if (local25 == 0)
                goto INSN_18446B59B
            endif
		    System.UInt32 local37 = local25 - 1
		    local25 = local37
		    if ( == 219) local25 = local37

		    INSN_18446B59B:
		    local25 += 1

		    Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Exception()
		    local25 += 1

		    .Enqueue(local3) //(T item)

		    if (local4 != 0)
                goto INSN_18446B72D
            endif

		    if (local25 == 0)
                goto INSN_18446B4D0
            endif
		    System.UInt32 local41 = local25 - 1

		    if ( != 251)
                goto INSN_18446B4D0
            endif
		    local25 = local41

		    INSN_18446B6A2:
		    local41 = local25

		    if (local4 != 0)
                goto INSN_18446B751
            endif
		    return
		endif
        

		INSN_18446B6E5:
		throw new System.NullReferenceException()

		INSN_18446B6F5:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18446B70B:

		INSN_18446B716:

		INSN_18446B72D:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18446B751:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	System.Void OnStatusChanged(Steamworks.SteamNetConnectionStatusChangedCallback_t newState)
		ulong local3 = 0
		System.Int32 6 = 6
		System.String[] local6 = new System.String[0]

		if ("ClientSteamTransport.OnStatusChanged - status = (" != 0)

		    if ("ClientSteamTransport.OnStatusChanged - status = (" == 0)
                goto INSN_18446A7CC
            endif
		endif
        
		local6[0] = "ClientSteamTransport.OnStatusChanged - status = ("

		System.String string = .ToString()

		if (string == 0)
            goto INSN_18446A3DE
        endif

		if (string == 0)
            goto INSN_18446A7EB
        endif

		INSN_18446A3DE:
		local6[1] = string

		if (") " == 0)
            goto INSN_18446A422
        endif

		if (") " == 0)
            goto INSN_18446A809
        endif

		INSN_18446A422:
		local6[2] = ") "

		if (") " == 0)
            goto INSN_18446A49F
        endif

		if (") " == 0)
            goto INSN_18446A827
        endif

		INSN_18446A49F:
		local6[3] = ") "

		if (", Connection = " == 0)
            goto INSN_18446A4E3
        endif

		if (", Connection = " == 0)
            goto INSN_18446A845
        endif

		INSN_18446A4E3:
		local6[4] = ", Connection = "

		[instruction error - managed method being called is null]

		if (local4 == 0)
            goto INSN_18446A533
        endif

		if (local4 == 0)
            goto INSN_18446A863
        endif

		INSN_18446A533:
		local6[5] = local4

		System.String string2 = System.String.Concat(local6) //(String[] values)

		UnityEngine.Debug.Log(string2) //(Object message)

		if (local10 != 3)
            goto INSN_18446A5CD
        endif

		if (string2 == 0)
            goto INSN_18446A5C8
        endif

		[instruction error - managed method being called is null]

		INSN_18446A5C8:

		INSN_18446A5CD:

		if (local10 > 1)
            goto INSN_18446A5C8
        endif
		  = .

		System.Boolean boolean = .TryGetValue()

		if (constant89 == 0)
            goto INSN_18446A70B
        endif

		System.String string3 = boolean.ToString()
		local21 = boolean

		[instruction error - managed method being called is null]

		INSN_18446A70B:
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient = this._NetClient
		ulong local24 = 0

		_NetClient.CloseConnection()
		  = local24.

		System.String string4 = System.String.Concat()

		Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Exception()
		return
		throw new System.NullReferenceException()

		INSN_18446A7CC:
		throw new System.IndexOutOfRangeException()

		INSN_18446A7EB:
		throw new System.IndexOutOfRangeException()

		INSN_18446A809:
		throw new System.IndexOutOfRangeException()

		INSN_18446A827:
		throw new System.IndexOutOfRangeException()

		INSN_18446A845:
		throw new System.IndexOutOfRangeException()

		INSN_18446A863:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	System.Void OnDataReceived(Stunlock.Network.Steam.Wrapper.NetMessage message)
		. = 18446744073709551614
		ulong local2 = 0
		System.Int32 _TempLargestMessageSizeReceivedPerSecond = this._TempLargestMessageSizeReceivedPerSecond
		  = message.

		System.Int32 int32 = System.Math.Max()
		this._TempLargestMessageSizeReceivedPerSecond = int32
		  = message.

		..ctor()
		Stunlock.Network.ClientTransportCallbacks Callbacks = this.<Callbacks>k__BackingField

		[instruction error - managed method being called is null]

		Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Exception()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	System.Void UpdateStatistics(System.Double timeNow)
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient = this._NetClient

		Stunlock.Network.Steam.Wrapper.QuickConnectionStatus quickConnectionStatus = .GetQuickConnectionStatus()
		System.Single local8 = local7 / 1000
		ulong local9 = 0
		System.Int32 120 = 120
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient2 = this._NetClient

		System.Boolean boolean = _NetClient2.TryGetCurrentConnectionState(local9) //(SteamNetConnectionStatusChangedCallback_t& connectionState)

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (this._CachedServerIP != boolean)

		        System.String string = Stunlock.Network.IPUtility.IpToString(boolean) //(UInt32 unIP)
		        this._CachedServerIP = boolean
		    endif
            
		else
		endif
        
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient3 = this._NetClient

		Stunlock.Network.Steam.Wrapper.QuickConnectionStatus quickConnectionStatus2 = .GetQuickConnectionStatus()
		System.Single outPacketsPerSec = quickConnectionStatus2.OutPacketsPerSec
		System.Int32 _TotalMessagesSent = this._TotalMessagesSent
		System.Int32 _TotalMessagesReceived = this._TotalMessagesReceived
		this._ClientTransportStats = 0
		System.Int32 _TempLargestMessageSizeSentPerSecond = this._TempLargestMessageSizeSentPerSecond
		System.Int32 _TempLargestMessageSizeReceivedPerSecond = this._TempLargestMessageSizeReceivedPerSecond
		this._ClientTransportStats.PacketsSentPerSecond = quickConnectionStatus2
		this._ClientTransportStats.MessagesReceivedPerSecond = _TotalMessagesReceived
		System.Int32 _TotalMessagesSent2 = this._TotalMessagesSent
		this._LastSentMessages = _TotalMessagesSent2
		System.Int32 _TotalMessagesReceived2 = this._TotalMessagesReceived
		this._LastReceivedMessages = _TotalMessagesReceived2
		this._TempLargestMessageSizeReceivedPerSecond = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	System.Void Shutdown(Stunlock.Network.ConnectionStatusChangeReason reason)
		System.Int32 120 = 120
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient = this._NetClient

		System.Boolean boolean = _NetClient.TryGetCurrentConnectionState()

		System.String string = boolean.ToString()
		local11 = boolean

		System.String string2 = System.String.Concat("ClientSteamTransport.Shutdown - ConnectionState = ", string) //(String str0, String str1)

		UnityEngine.Debug.Log(string2) //(Object message)
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient2 = this._NetClient

		_NetClient2.CloseConnection()

		.Dispose()
		Stunlock.Network.Steam.Wrapper.SteamNetworkingClient _NetClient3 = this._NetClient

		_NetClient3.CloseConnection()
		Stunlock.Network.Steam.Wrapper.MessageHandler _MessageHandler = _NetClient3._MessageHandler

		_MessageHandler.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ClientSteamTransportLayer
	Unity.Collections.NativeArray`1<System.Byte> <.ctor>b__23_0()
		ulong local1 = 0
		this. = local1
		this. = local1

		this..ctor()
		return this


