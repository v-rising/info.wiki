Type: LidgrenServer


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	Stunlock.Network.ServerTransportCallbacks get_Callbacks()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	System.Void set_Callbacks(Stunlock.Network.ServerTransportCallbacks value)
		this.<Callbacks>k__BackingField = constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	Stunlock.Network.SimulationData get_SimulatedLatency()
		ulong local1 = 0
		this. = local1
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	System.Void set_SimulatedLatency(Stunlock.Network.SimulationData value)



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	System.Int32 get_ConnectionsCount()
		Lidgren.Network.NetServer _NetServer = this._NetServer

		System.Int32 connectionsCount = _NetServer.ConnectionsCount
		return connectionsCount
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	Stunlock.Network.ServerTransportStats GetNetworkData()
		return constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	System.Void GetConnectAddress(Stunlock.Network.ConnectAddress& primary, Stunlock.Network.ConnectAddress& secondary)

		Stunlock.Network.ConnectAddress connectAddress = Stunlock.Network.ConnectAddress.CreateLidgrenIPv4()
		  = connectAddress.
		System.Byte byte0028 = connectAddress.Address.bytes.byte0028
		primary.Protocol = constant3
		primary. = 
		primary.Address.bytes.byte0028 = byte0028

		Stunlock.Network.ConnectAddress invalid = Stunlock.Network.ConnectAddress.Invalid
		  = invalid.
		System.Byte byte00282 = invalid.Address.bytes.byte0028
		secondary.Protocol = constant5
		secondary. = 
		secondary.Address.bytes.byte0028 = byte00282
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	System.Void .ctor(System.String appIdentifier, System.String publicIP, System.Net.IPAddress bindAddress, System.UInt16 port, Stunlock.Network.SimulationData simulationData)
		ulong local6 = 0

		this.SimulatedLatency = local6
		ulong local7 = 0

		..ctor()
		this._ReceiveBuffer = local7
		Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup netConnectionLookup = new Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup()

		netConnectionLookup..ctor()
		System.Collections.Generic.Dictionary`2<Stunlock.Network.Lidgren.LidgrenNetConnectionId,Lidgren.Network.NetConnection> dictionary = new System.Collections.Generic.Dictionary`2<Stunlock.Network.Lidgren.LidgrenNetConnectionId,Lidgren.Network.NetConnection>()

		dictionary..ctor(128) //(Int32 capacity)
		netConnectionLookup._ConnectionIdToConnection = dictionary
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Stunlock.Network.Lidgren.LidgrenNetConnectionId> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Stunlock.Network.Lidgren.LidgrenNetConnectionId>()

		dictionary2..ctor(128) //(Int32 capacity)
		netConnectionLookup._EndPointToConnectionId = dictionary2
		this._NetConnectionLookup = netConnectionLookup
		this._PublicIP = publicIP
		this._Port = 0
		Lidgren.Network.NetPeerConfiguration netPeerConfiguration = new Lidgren.Network.NetPeerConfiguration()

		netPeerConfiguration..ctor(appIdentifier) //(String appIdentifier)

		netPeerConfiguration.NetworkThreadName = "Server Network Thread"

		netPeerConfiguration.LocalAddress = bindAddress

		netPeerConfiguration.set_Port()
		netPeerConfiguration.m_unreliableSizeBehaviour = 2
		ulong local19 = 0
		System.Int32 32 = 32

		netPeerConfiguration.SetMessageTypeEnabled(32, local19) //(NetIncomingMessageType type, Boolean enabled)
		netPeerConfiguration.m_maximumConnections = 1000

		netPeerConfiguration.RecycledCacheMaxCount = 0x1000

		netPeerConfiguration.SendBufferSize = 0x7FFFF
		System.UInt16 _Port = this._Port

		System.String string = System.String.Format("Opening Lidgren socket on port: {0}", _Port) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		Lidgren.Network.NetServer netServer = new Lidgren.Network.NetServer()

		netServer..ctor(netPeerConfiguration) //(NetPeerConfiguration config)
		this._NetServer = netServer
		Lidgren.Network.NetServer _NetServer = this._NetServer

		_NetServer.Start()
		System.Collections.Generic.List`1<Lidgren.Network.NetIncomingMessage> list = new System.Collections.Generic.List`1<Lidgren.Network.NetIncomingMessage>()

		list..ctor(0x1000) //(Int32 capacity)
		this._IncomingMessages = list
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	System.Void Update(System.Double timeNow)
		Lidgren.Network.NetServer _NetServer = this._NetServer
		Lidgren.Network.NetPeerStatistics m_statistics = _NetServer.m_statistics
		System.Int32 m_receivedPackets = m_statistics.m_receivedPackets
		System.Int32 m_sentPackets = m_statistics.m_sentPackets
		System.Int32 m_receivedBytes = m_statistics.m_receivedBytes
		System.Int32 m_sentBytes = m_statistics.m_sentBytes

		.Update(timeNow, m_sentBytes, m_receivedBytes, m_sentPackets, m_receivedPackets) //(Double timeNow, Int64 sentBytes, Int64 receivedBytes, Int64 sentPackets, Int64 receivedPackets)

		this.ReadMessages()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	Stunlock.Network.StunNetSendResult SendMessage(Stunlock.Network.NetConnectionId connectionId, Stunlock.Network.NetBufferOut& netBufferOut, System.Boolean reliable)
		Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup _NetConnectionLookup = this._NetConnectionLookup

		System.Boolean boolean = _NetConnectionLookup.TryGetConnection()

		if (boolean != False)

		    if ( != 5)
                goto INSN_184577699
            endif
		    Lidgren.Network.NetServer _NetServer = this._NetServer

		    System.Int32 lengthBytes = netBufferOut.LengthBytes

		    Lidgren.Network.NetOutgoingMessage netOutgoingMessage = _NetServer.CreateMessage(lengthBytes) //(Int32 initialCapacity)

		    System.Int32 lengthBytes2 = netBufferOut.LengthBytes

		    if (lengthBytes2 > 0)

		        System.Int32 lengthBytes3 = netBufferOut.LengthBytes

		        Unity.Collections.NativeArray`1.Copy()
		    endif
            
		    System.Int32 m_bitLength = netBufferOut.m_bitLength

		    netOutgoingMessage.LengthBits = m_bitLength
		    Lidgren.Network.NetServer _NetServer2 = this._NetServer

		    Lidgren.Network.NetSendResult netSendResult = _NetServer2.SendMessage()
		    System.Int32 local26 = netSendResult.value__
		    System.Int32 local27 = netSendResult.value__

		    if (netSendResult == 0)
                goto INSN_18457763C
            endif

		    if (netSendResult == 0)
                goto INSN_184577627
            endif

		    if (netSendResult == 0)
                goto INSN_184577627
            endif

		    if (local27 != 1)
                goto INSN_18457763C
            endif

		    System.Int32 lengthBytes4 = netOutgoingMessage.LengthBytes

		    System.String string = System.String.Format("SendPacketToClient(): Message was dropped. LengthBytes: {0}", lengthBytes4) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_184577627:

		    System.Int32 lengthBytes5 = netOutgoingMessage.LengthBytes

		    if (lengthBytes5 <= )
                goto INSN_18457763C
            endif
		    string. = lengthBytes5

		    INSN_18457763C:
		    lengthBytes5 = local26
		    return lengthBytes5
		endif
        

		System.String string2 = System.String.Format("Unable to SendMessage to netEndPoint: {0}. ConnectionsWaitingForApproval doesn't contain the netEndPoint.", connectionId) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string2) //(Object message)

		INSN_184577699:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	System.Void ReadMessages()
		ulong local2 = 0
		System.Collections.Generic.List`1<Lidgren.Network.NetIncomingMessage> _IncomingMessages = this._IncomingMessages

		_IncomingMessages.Clear()
		Lidgren.Network.NetServer _NetServer = this._NetServer
		System.Collections.Generic.List`1<Lidgren.Network.NetIncomingMessage> _IncomingMessages2 = this._IncomingMessages

		System.Int32 int32 = _NetServer.ReadMessages(_IncomingMessages2) //(IList`1 addTo)

		if (local2 < )
		    System.Collections.Generic.List`1<Lidgren.Network.NetIncomingMessage> _IncomingMessages3 = this._IncomingMessages
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _IncomingMessages3._items
		    T t = _items[local2]
		      = .

		    if (local2 > 128)

		        if (local2 != 256)

		            if (local2 == 512)

		                System.String string = t.ReadString()

		                UnityEngine.Debug.LogWarning(string) //(Object message)
		            else

		                if (local2 == 1024)

		                    System.String string2 = t.ReadString()

		                    UnityEngine.Debug.LogError(string2) //(Object message)
		                else

		                    if (local2 == 1)

		                        this.OnStatusChanged()
		                    else

		                        if (local2 == 8)

		                            System.Int32 lengthBytes = t.LengthBytes

		                            if (lengthBytes > )
		                                this._NetworkStats._TempMaxBytesReceivedPerSecond = lengthBytes
		                            endif
                                    

		                            this.OnDataReceived()
		                        else

		                            if (local2 == 128)
		                            endif
                                    

		                            System.String string3 = t.ReadString()

		                            UnityEngine.Debug.Log(string3) //(Object message)
		                        endif
                                
		                        local2 += 1

		                        UnityEngine.Debug.LogException()
		                        local2 += 1

		                        .Recycle()

		                        if (local2 != 0)
                                    goto INSN_18457740C
                                endif

		                        if (local2 == 0)
                                    goto INSN_1845773E7
                                endif
		                        System.Int32 -1 = 4294967295

		                        INSN_1845773E7:
		                        local2 += 1
		                    endif
                            
		                    return
		                    throw new System.NullReferenceException()

		                    INSN_18457740C:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	System.Void OnStatusChanged(Lidgren.Network.NetIncomingMessage message)
		ulong local2 = 0
		System.Net.IPEndPoint m_senderEndPoint = message.m_senderEndPoint

		System.Byte byte = message.ReadByte()

		if (byte == constant8)

		    if (byte != constant9)
		        Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup _NetConnectionLookup = this._NetConnectionLookup
		        System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Stunlock.Network.Lidgren.LidgrenNetConnectionId> _EndPointToConnectionId = _NetConnectionLookup._EndPointToConnectionId

		        System.Boolean boolean = _EndPointToConnectionId.TryGetValue(m_senderEndPoint, local2) //(TKey key, TValue& value)

		        if (boolean != False)

		            System.String string = System.String.Format("Got a second connect status change for netEndPoint: {0}.", m_senderEndPoint) //(String format, Object arg0)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup _NetConnectionLookup2 = this._NetConnectionLookup
		        Lidgren.Network.NetConnection m_senderConnection = message.m_senderConnection
		        Stunlock.Network.Lidgren.LidgrenNetConnectionId lidgrenNetConnectionId = new Stunlock.Network.Lidgren.LidgrenNetConnectionId()

		        lidgrenNetConnectionId..ctor()
		        System.Net.IPEndPoint m_remoteEndPoint = m_senderConnection.m_remoteEndPoint
		        lidgrenNetConnectionId.IPEndPoint = m_remoteEndPoint
		        System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Stunlock.Network.Lidgren.LidgrenNetConnectionId> _EndPointToConnectionId2 = _NetConnectionLookup2._EndPointToConnectionId
		        throw new System.NullReferenceException()
		        System.Collections.Generic.Dictionary`2<Stunlock.Network.Lidgren.LidgrenNetConnectionId,Lidgren.Network.NetConnection> _ConnectionIdToConnection = _NetConnectionLookup2._ConnectionIdToConnection
		        throw new System.NullReferenceException()

		        [instruction error - managed method being called is null]
		    endif
            
		    return
		endif
        

		if (byte != constant39)
            goto INSN_184576ECE
        endif
		Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup _NetConnectionLookup3 = this._NetConnectionLookup
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Stunlock.Network.Lidgren.LidgrenNetConnectionId> _EndPointToConnectionId3 = _NetConnectionLookup3._EndPointToConnectionId

		System.Boolean boolean2 = _EndPointToConnectionId3.TryGetValue(m_senderEndPoint, local2) //(TKey key, TValue& value)

		if (boolean2 == False)
            goto INSN_184577061
        endif
		Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup _NetConnectionLookup4 = this._NetConnectionLookup
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Stunlock.Network.Lidgren.LidgrenNetConnectionId> _EndPointToConnectionId4 = _NetConnectionLookup4._EndPointToConnectionId

		System.Boolean boolean3 = _EndPointToConnectionId4.TryGetValue(m_senderEndPoint, local2) //(TKey key, TValue& value)

		if (boolean3 == False)
            goto INSN_184576FF4
        endif
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Stunlock.Network.Lidgren.LidgrenNetConnectionId> _EndPointToConnectionId5 = _NetConnectionLookup4._EndPointToConnectionId

		System.Boolean boolean4 = _EndPointToConnectionId5.Remove(m_senderEndPoint) //(TKey key)
		System.Collections.Generic.Dictionary`2<Stunlock.Network.Lidgren.LidgrenNetConnectionId,Lidgren.Network.NetConnection> _ConnectionIdToConnection2 = _NetConnectionLookup4._ConnectionIdToConnection

		System.Boolean boolean5 = _ConnectionIdToConnection2.Remove(local2) //(TKey key)

		INSN_184576FF4:

		if ( == local2)
            goto INSN_184576ECE
        endif

		System.String string2 = message.ReadString()

		Stunlock.Network.ConnectionStatusChangeReason connectionStatusChangeReason = Stunlock.Network.NetConnectionHelpers.GetConnectionStatusChangeReason(string2, local2) //(String connectionStatusChangeReason, String& extraData)

		.Invoke(connectionStatusChangeReason, local2, local2) //(ConnectionStatusChangeReason changeReason, NetConnectionId netConnectionId, String extraData)

		INSN_184577061:

		System.String string3 = System.String.Format("Unable to process StatusChanged for netEndPoint: {0}. Connection lookup did not contain the connection. Status {1}", m_senderEndPoint, connectionStatusChangeReason) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string3) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	System.Void OnDataReceived(Lidgren.Network.NetIncomingMessage message)
		ulong local2 = 0
		Lidgren.Network.NetConnection m_senderConnection = message.m_senderConnection

		if (m_senderConnection.m_status == 5)

		    if (this.<Callbacks>k__BackingField != 0)
		        Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup _NetConnectionLookup = this._NetConnectionLookup
		        System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Stunlock.Network.Lidgren.LidgrenNetConnectionId> _EndPointToConnectionId = _NetConnectionLookup._EndPointToConnectionId

		        System.Boolean boolean = _EndPointToConnectionId.TryGetValue()

		        if (boolean == False)
                    goto INSN_184576C55
                endif
		        System.Byte[] m_data = message.m_data
		        Unity.Collections.NativeArray`1<System.Byte> _ReceiveBuffer = this._ReceiveBuffer

		        System.Int32 lengthBytes = message.LengthBytes

		        Unity.Collections.NativeArray`1.Copy()
		        Unity.Collections.NativeArray`1<System.Byte> _ReceiveBuffer2 = this._ReceiveBuffer

		        System.Int64 position = message.Position
		        lengthBytes = local14

		        ..ctor(_ReceiveBuffer2, lengthBytes, position) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)
		        Stunlock.Network.ServerTransportCallbacks Callbacks = this.<Callbacks>k__BackingField

		        [instruction error - managed method being called is null]
		    endif
            
		    return

		    INSN_184576C55:
		    System.Net.IPEndPoint m_senderEndPoint = message.m_senderEndPoint

		    System.String string = System.String.Format("Unable to process DataReceived for netEndPoint: {0}. Connection lookup did not contain the connection.", m_senderEndPoint) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	System.Void Shutdown(Stunlock.Network.ConnectionStatusChangeReason reason)
		throw new System.MissingMethodException()
		Lidgren.Network.NetServer _NetServer = this._NetServer

		System.String string = Stunlock.Network.NetConnectionHelpers.Serialize(reason) //(ConnectionStatusChangeReason connectionStatusChangeReason)

		_NetServer.Shutdown(string) //(String bye)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	System.Void Disconnect(Stunlock.Network.NetConnectionId netConnectionId, Stunlock.Network.ConnectionStatusChangeReason reason, System.String extraMessage)
		Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup _NetConnectionLookup = this._NetConnectionLookup

		System.Boolean boolean = _NetConnectionLookup.TryGetConnection()

		if (boolean != False)

		    System.String connectionStatusChangeReasonString = Stunlock.Network.NetConnectionHelpers.GetConnectionStatusChangeReasonString(reason, extraMessage) //(ConnectionStatusChangeReason connectionStatusChangeReason, String extraData)

		    local5.Disconnect(connectionStatusChangeReasonString) //(String byeMessage)
		    return
		endif
        

		System.String string = System.String.Format("Unable to Disconnect netConnectionId: {0}. GetConnection returned null.", netConnectionId) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	System.Single GetLatency(Stunlock.Network.NetConnectionId netConnectionId)
		Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup _NetConnectionLookup = this._NetConnectionLookup

		System.Boolean boolean = _NetConnectionLookup.TryGetConnection()

		if (boolean != False)

		    System.Single averageRoundtripTime = local3.AverageRoundtripTime
		    return averageRoundtripTime
		endif
        

		System.String string = System.String.Format("Unable to GetLatency for netConnectionId: {0}. GetConnection returned null.", netConnectionId) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local11 = 0
		return local11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer
	System.Boolean IsConnected(Stunlock.Network.NetConnectionId netConnectionId)
		Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup _NetConnectionLookup = this._NetConnectionLookup

		System.Boolean boolean = _NetConnectionLookup.TryGetConnection()

		if (boolean != False)
		    System.Boolean local6 =  == 5
		    return local6
		endif
        

		System.String string = System.String.Format("Unable to GetConnectionStatus for netConnectionId: {0}. GetConnection returned null.", netConnectionId) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local10 = 0
		return local10
		throw new System.NullReferenceException()


