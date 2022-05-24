Type: LidgrenClient


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	Stunlock.Network.ClientTransportCallbacks get_Callbacks()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	System.Void set_Callbacks(Stunlock.Network.ClientTransportCallbacks value)
		this.<Callbacks>k__BackingField = constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	Stunlock.Network.ClientConnectData get_ConnectionData()
		this. = 
		this._NetClient = 
		this._NetworkData.LastSecondSentBytes = 
		this._NetworkData.LastSecondSentPackets = 
		this._NetworkData.LastSecondSentMessages = 
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	System.Single get_Latency()
		Lidgren.Network.NetClient _NetClient = this._NetClient

		Lidgren.Network.NetConnection serverConnection = _NetClient.ServerConnection

		if (serverConnection != 0)
		    Lidgren.Network.NetClient _NetClient2 = this._NetClient

		    Lidgren.Network.NetConnection serverConnection2 = _NetClient2.ServerConnection

		    System.Single averageRoundtripTime = serverConnection2.AverageRoundtripTime
		    return averageRoundtripTime
		endif
        
		ulong local9 = 0
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	System.String get_ServerIP()
		Lidgren.Network.NetClient _NetClient = this._NetClient

		Lidgren.Network.NetConnection serverConnection = _NetClient.ServerConnection

		if (serverConnection != 0)
		    Lidgren.Network.NetClient _NetClient2 = this._NetClient
		    System.Net.IPEndPoint _CachedServerIp = this._CachedServerIp

		    Lidgren.Network.NetConnection serverConnection2 = _NetClient2.ServerConnection

		    if (_CachedServerIp != serverConnection2.m_remoteEndPoint)
		        Lidgren.Network.NetClient _NetClient3 = this._NetClient

		        Lidgren.Network.NetConnection serverConnection3 = _NetClient3.ServerConnection
		        System.Net.IPEndPoint m_remoteEndPoint = serverConnection3.m_remoteEndPoint
		        this._CachedServerIp = m_remoteEndPoint
		        System.Net.IPEndPoint _CachedServerIp2 = this._CachedServerIp

		        System.String string = _CachedServerIp2.ToString()
		        this._CachedServerIpAsString = string
		    endif
            
		    System.String _CachedServerIpAsString = this._CachedServerIpAsString
		    return _CachedServerIpAsString
		endif
        
		return "0.0.0.0"
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	Stunlock.Network.SimulationData get_SimulatedLatency()
		ulong local1 = 0
		this. = local1
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	System.Void set_SimulatedLatency(Stunlock.Network.SimulationData value)



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	System.Void .ctor(System.String appIdentifier, System.Int32 maximumHandshakeAttempts, System.Single connectionTimeout, Stunlock.Network.SimulationData simulationData)
		ulong local5 = 0

		this.SimulatedLatency = local5
		ulong local6 = 0

		..ctor()
		ulong local8 = 0
		this._ReceiveBuffer = local6

		..ctor()
		this._HailMessageBuffer = local8
		Lidgren.Network.NetPeerConfiguration netPeerConfiguration = new Lidgren.Network.NetPeerConfiguration()

		netPeerConfiguration..ctor(appIdentifier) //(String appIdentifier)

		netPeerConfiguration.NetworkThreadName = "Client Network Thread"
		netPeerConfiguration.m_unreliableSizeBehaviour = 2

		netPeerConfiguration.MaximumHandshakeAttempts = maximumHandshakeAttempts
		netPeerConfiguration.m_resendHandshakeInterval = 3

		netPeerConfiguration.ConnectionTimeout = connectionTimeout

		netPeerConfiguration.SendBufferSize = 0x7FFFF
		Lidgren.Network.NetClient netClient = new Lidgren.Network.NetClient()

		netClient..ctor(netPeerConfiguration) //(NetPeerConfiguration config)
		this._NetClient = netClient
		Lidgren.Network.NetClient _NetClient = this._NetClient

		_NetClient.Start()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	Stunlock.Network.ClientTransportStats GetNetworkData()
		return constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	System.Void Connect(Stunlock.Network.ClientConnectData connectData)
		  = connectData.
		  = connectData.

		if (constant5 != 1)

		    System.String string = connectData.ToString()

		    System.String string2 = System.String.Concat("Attempting to connect via lidgren to a non-lidgren ConnectAddress: ", string) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		endif
        
		Lidgren.Network.NetClient _NetClient = this._NetClient
		  = connectData.
		  = connectData.

		System.String string3 = .ToString()
		  = connectData.

		Lidgren.Network.NetConnection netConnection = _NetClient.Connect()
		  = connectData.
		this._LastConnectionData = constant19
		  = connectData.
		this. = 0
		System.UInt64 platformId = connectData.PlatformId
		this. = constant19
		System.String password = connectData.Password
		this._LastConnectionData.PlatformId = platformId
		this._LastConnectionData.Password = password
		this._ReconnectEnabled = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	System.Void Reconnect()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	System.Void Disconnect(Stunlock.Network.ConnectionStatusChangeReason reason)
		Lidgren.Network.NetClient _NetClient = this._NetClient

		System.String string = Stunlock.Network.NetConnectionHelpers.Serialize(reason) //(ConnectionStatusChangeReason connectionStatusChangeReason)

		_NetClient.Disconnect(string) //(String byeMessage)
		this._ReconnectEnabled = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	System.Void Update(System.Double timeNow)
		Lidgren.Network.NetClient _NetClient = this._NetClient
		Lidgren.Network.NetPeerStatistics m_statistics = _NetClient.m_statistics

		Lidgren.Network.NetConnection serverConnection = _NetClient.ServerConnection

		if (serverConnection != 0)
		    Lidgren.Network.NetClient _NetClient2 = this._NetClient

		    Lidgren.Network.NetConnection serverConnection2 = _NetClient2.ServerConnection

		    System.Single averageRoundtripTime = serverConnection2.AverageRoundtripTime
		else
		    ulong local11 = 0
		endif
        
		Lidgren.Network.NetClient _NetClient3 = this._NetClient

		Lidgren.Network.NetConnection serverConnection3 = _NetClient3.ServerConnection

		if (serverConnection3 == 0)
            goto INSN_184576141
        endif
		Lidgren.Network.NetClient _NetClient4 = this._NetClient
		System.Net.IPEndPoint _CachedServerIp = this._CachedServerIp

		Lidgren.Network.NetConnection serverConnection4 = _NetClient4.ServerConnection

		if (_CachedServerIp == serverConnection4.m_remoteEndPoint)
            goto INSN_184576138
        endif
		Lidgren.Network.NetClient _NetClient5 = this._NetClient

		Lidgren.Network.NetConnection serverConnection5 = _NetClient5.ServerConnection
		System.Net.IPEndPoint m_remoteEndPoint = serverConnection5.m_remoteEndPoint
		this._CachedServerIp = m_remoteEndPoint
		System.Net.IPEndPoint _CachedServerIp2 = this._CachedServerIp

		System.String string = _CachedServerIp2.ToString()
		this._CachedServerIpAsString = string

		INSN_184576138:

		INSN_184576141:
		System.Int32 m_receivedPackets = m_statistics.m_receivedPackets
		System.Int32 m_sentPackets = m_statistics.m_sentPackets
		System.Int32 m_receivedBytes = m_statistics.m_receivedBytes
		System.Int32 m_sentBytes = m_statistics.m_sentBytes

		.Update(timeNow, local11, "0.0.0.0", m_sentBytes, m_receivedBytes, m_sentPackets, m_receivedPackets) //(Double timeNow, Single latency, String serverIP, Int64 sentBytes, Int64 receivedBytes, Int64 sentPackets, Int64 receivedPackets)

		this.ReadMessages()

		if (this._ReconnectEnabled == False)
            goto INSN_1845761BB
        endif
		Lidgren.Network.NetClient _NetClient6 = this._NetClient

		if ( != 2)
            goto INSN_1845761BB
        endif

		Lidgren.Network.NetConnectionStatus connectionStatus = _NetClient6.ConnectionStatus

		INSN_1845761BB:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	Stunlock.Network.StunNetSendResult SendMessage(Stunlock.Network.NetBufferOut& netBufferOut, System.Boolean reliable)
		Lidgren.Network.NetClient _NetClient = this._NetClient

		System.Int32 lengthBytes = netBufferOut.LengthBytes

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = _NetClient.CreateMessage(lengthBytes) //(Int32 initialCapacity)

		System.Int32 lengthBytes2 = netBufferOut.LengthBytes

		if (lengthBytes2 > 0)

		    System.Int32 lengthBytes3 = netBufferOut.LengthBytes

		    Unity.Collections.NativeArray`1.Copy()
		endif
        
		System.Int32 m_bitLength = netBufferOut.m_bitLength

		netOutgoingMessage.LengthBits = m_bitLength
		Lidgren.Network.NetClient _NetClient2 = this._NetClient

		Lidgren.Network.NetSendResult netSendResult = _NetClient2.SendMessage()
		System.Int32 local21 = netSendResult.value__
		System.Int32 local22 = netSendResult.value__

		if (netSendResult == 0)
            goto INSN_184575F2D
        endif

		if (netSendResult == 0)
            goto INSN_184575F18
        endif

		if (netSendResult == 0)
            goto INSN_184575F18
        endif

		if (local22 != 1)
            goto INSN_184575F2D
        endif

		System.Int32 lengthBytes4 = netOutgoingMessage.LengthBytes

		System.String string = System.String.Format("SendPacketToServer(): Message was dropped. LengthBytes: {0}", lengthBytes4) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_184575F18:

		System.Int32 lengthBytes5 = netOutgoingMessage.LengthBytes

		if (lengthBytes5 <= )
            goto INSN_184575F2D
        endif
		string. = lengthBytes5

		INSN_184575F2D:
		lengthBytes5 = local21
		return lengthBytes5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	System.Void ReadMessages()
		ulong local2 = 0
		Lidgren.Network.NetClient _NetClient = this._NetClient

		Lidgren.Network.NetIncomingMessage netIncomingMessage = _NetClient.ReadMessage()

		if (netIncomingMessage != 0)
		    Lidgren.Network.NetIncomingMessageType m_incomingMessageType = netIncomingMessage.m_incomingMessageType

		    if (m_incomingMessageType > 128)

		        if (m_incomingMessageType != 256)

		            if (m_incomingMessageType == 512)

		                System.String string = netIncomingMessage.ReadString()

		                UnityEngine.Debug.LogWarning(string) //(Object message)
		            else

		                if (m_incomingMessageType == 1024)

		                    System.String string2 = netIncomingMessage.ReadString()

		                    UnityEngine.Debug.LogError(string2) //(Object message)
		                else

		                    if (m_incomingMessageType == 1)

		                        this.OnStatusChanged(netIncomingMessage) //(NetIncomingMessage message)
		                    else

		                        if (m_incomingMessageType == 8)

		                            System.Int32 lengthBytes = netIncomingMessage.LengthBytes

		                            if (lengthBytes > )
		                                this._NetworkData._TempMaxBytesReceivedPerSecond = lengthBytes
		                            endif
                                    

		                            this.OnDataReceived(netIncomingMessage) //(NetIncomingMessage message)
		                        else

		                            if (m_incomingMessageType == 128)
		                            endif
                                    

		                            System.String string3 = netIncomingMessage.ReadString()

		                            UnityEngine.Debug.Log(string3) //(Object message)
		                        endif
                                
		                        local2 += 1

		                        UnityEngine.Debug.LogException()
		                        local2 += 1

		                        .Recycle(netIncomingMessage) //(NetIncomingMessage msg)

		                        if (local2 != 0)
                                    goto INSN_184575D78
                                endif

		                        if (local2 != 0)
		                            System.Int32 -1 = 4294967295

		                            if ( == 159)
		                            endif
                                    
		                            return

		                            INSN_184575D78:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	System.Void OnStatusChanged(Lidgren.Network.NetIncomingMessage message)

		System.Byte byte = message.ReadByte()

		System.String string = message.ReadString()

		Stunlock.Network.ConnectionStatusChangeReason connectionStatusChangeReason = Stunlock.Network.NetConnectionHelpers.GetConnectionStatusChangeReason()

		if (byte == constant3)

		    if (string != 0)

		        [instruction error - managed method being called is null]
		    endif
            
		    return
		endif
        

		if (byte == constant7)

		    if (constant8 != 0)

		        [instruction error - managed method being called is null]
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	System.Void OnDataReceived(Lidgren.Network.NetIncomingMessage message)
		ulong local2 = 0

		if (this.<Callbacks>k__BackingField != local2)

		    System.Int32 lengthBytes = message.LengthBytes

		    if (lengthBytes > )

		        System.Int32 lengthBytes2 = message.LengthBytes
		        System.Int32 m_Length = this._ReceiveBuffer.m_Length

		        System.String string = System.String.Format("OnReliableEventsReceived Got message that was bigger: {0} than the buffer: {1}", lengthBytes2, lengthBytes2) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		    System.Byte[] m_data = message.m_data
		    Unity.Collections.NativeArray`1<System.Byte> _ReceiveBuffer = this._ReceiveBuffer

		    System.Int32 lengthBytes3 = message.LengthBytes

		    Unity.Collections.NativeArray`1.Copy()
		    Unity.Collections.NativeArray`1<System.Byte> _ReceiveBuffer2 = this._ReceiveBuffer

		    System.Int64 position = message.Position
		    lengthBytes3 = local16

		    ..ctor(_ReceiveBuffer2, lengthBytes3, position) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)
		    Stunlock.Network.ClientTransportCallbacks Callbacks = this.<Callbacks>k__BackingField

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenClient
	System.Void Shutdown(Stunlock.Network.ConnectionStatusChangeReason reason)
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		Lidgren.Network.NetClient _NetClient = this._NetClient

		System.String string = Stunlock.Network.NetConnectionHelpers.Serialize(reason) //(ConnectionStatusChangeReason connectionStatusChangeReason)

		_NetClient.Shutdown(string) //(String bye)
		this._ReconnectEnabled = False
		return
		throw new System.NullReferenceException()


