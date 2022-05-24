Type: NetConnection


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void UnconnectedHeartbeat(System.Double now)

		if (this.m_disconnectRequested != False)
		    System.String m_disconnectMessage = this.m_disconnectMessage
		    System.Int64 local4 = 1

		    this.ExecuteDisconnect(m_disconnectMessage, local4) //(String reason, Boolean sendByeMessage)
		endif
        

		if (this.m_connectRequested != False)
            goto INSN_1850BE8DA
        endif
		Lidgren.Network.NetPeerConfiguration m_peerConfiguration = this.m_peerConfiguration

		if (m_peerConfiguration <= 0)
            goto INSN_1850BE93B
        endif
		System.Int32 m_maximumHandshakeAttempts = m_peerConfiguration.m_maximumHandshakeAttempts

		if (this.m_handshakeAttempts >= m_maximumHandshakeAttempts)
            goto INSN_1850BE8C3
        endif

		if ("Time to resend handshake, but status is " == 0)
            goto INSN_1850BE853
        endif

		if ("Time to resend handshake, but status is " == 0)
            goto INSN_1850BE92D
        endif

		if ("Time to resend handshake, but status is " == 0)
            goto INSN_1850BE853
        endif

		if ("Time to resend handshake, but status is " == 0)
            goto INSN_1850BE849
        endif

		if ("Time to resend handshake, but status is " != 1)
            goto INSN_1850BE853
        endif

		this.SendConnectResponse()

		INSN_1850BE849:

		INSN_1850BE853:
		Lidgren.Network.NetPeer m_peer = this.m_peer
		local10 = m_status

		System.String string = local10.ToString()
		local13 = local10
		this.m_status = local13

		System.String string2 = System.String.Concat("Time to resend handshake, but status is ", string) //(String str0, String str1)

		m_peer.LogWarning(string2) //(String message)

		INSN_1850BE8C3:
		System.Int64 local17 = 1

		string.ExecuteDisconnect("Failed to establish connection - no response from remote host", local17) //(String reason, Boolean sendByeMessage)

		INSN_1850BE8DA:
		  = string.

		if (string2 > 7)
            goto INSN_1850BE92D
        endif
		string += constant24
		System.Int64 local19 = 1

		string.ExecuteDisconnect("Reconnecting", local19) //(String reason, Boolean sendByeMessage)
		  = string.

		[instruction error - managed method being called is null]

		INSN_1850BE92D:

		string.SendConnect(now) //(Double now)

		INSN_1850BE93B:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void ExecuteDisconnect(System.String reason, System.Boolean sendByeMessage)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		Lidgren.Network.NetSenderChannelBase[] m_sendChannels = this.m_sendChannels

		while (local6 < m_sendChannels.Length)
		    Lidgren.Network.NetSenderChannelBase netSenderChannelBase = m_sendChannels[local5]

		    if (netSenderChannelBase != 0)

		        netSenderChannelBase.Reset()
		    endif
            
		    local5 += 1
		    local6 = local5
		endwhile
        

		if (sendByeMessage == False)
            goto INSN_1850BB8E0
        endif
		Lidgren.Network.NetPeer m_peer = this.m_peer

		[instruction error - managed method being called is null]

		if (m_sendChannels != 0)
            goto INSN_1850BB885
        endif
		System.Int32 m_stringLength = reason.m_stringLength
		m_stringLength += 2

		INSN_1850BB885:
		System.Int64 local13 = 1

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = m_peer.CreateMessage(local13) //(Int32 initialCapacity)

		netOutgoingMessage.Write(reason) //(String source)
		netOutgoingMessage.m_messageType = 135

		System.Int32 int32 = System.Threading.Interlocked.Increment()
		Lidgren.Network.NetPeer m_peer2 = this.m_peer
		System.Net.IPEndPoint m_remoteEndPoint = this.m_remoteEndPoint

		m_peer2.SendLibrary(netOutgoingMessage, m_remoteEndPoint) //(NetOutgoingMessage msg, IPEndPoint recipient)

		INSN_1850BB8E0:

		if (this.m_status == 2)
            goto INSN_1850BB8FD
        endif
		System.Int32 7 = 7

		this.SetStatus(7, reason) //(NetConnectionStatus status, String reason)

		INSN_1850BB8FD:
		this.m_status = 7
		Lidgren.Network.NetPeer m_peer3 = this.m_peer
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes = m_peer3.m_handshakes

		System.Threading.Monitor.Enter(m_handshakes, local4) //(Object obj, Boolean& lockTaken)
		Lidgren.Network.NetPeer m_peer4 = this.m_peer
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes2 = m_peer4.m_handshakes
		System.Net.IPEndPoint m_remoteEndPoint2 = this.m_remoteEndPoint

		System.Boolean boolean = m_handshakes2.Remove(m_remoteEndPoint2) //(TKey key)

		if ( == 0)
            goto INSN_1850BB98E
        endif

		System.Threading.Monitor.Exit(m_handshakes) //(Object obj)

		INSN_1850BB98E:

		if (constant28 != 0)
            goto INSN_1850BB9FD
        endif
		. = 0
		. = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void SendConnect(System.Double now)
		Lidgren.Network.NetPeerConfiguration m_peerConfiguration = this.m_peerConfiguration
		System.String m_appIdentifier = m_peerConfiguration.m_appIdentifier
		Lidgren.Network.NetOutgoingMessage m_localHailMessage = this.m_localHailMessage
		System.Int32 m_stringLength = m_appIdentifier.m_stringLength

		if (m_localHailMessage == 0)
		else
		    System.Int32 m_bitLength = m_localHailMessage.m_bitLength
		    m_bitLength += 7
		endif
        
		Lidgren.Network.NetPeer m_peer = this.m_peer
		m_stringLength += 13
		m_stringLength += m_bitLength

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = m_peer.CreateMessage(m_stringLength) //(Int32 initialCapacity)
		netOutgoingMessage.m_messageType = 131
		Lidgren.Network.NetPeerConfiguration m_peerConfiguration2 = this.m_peerConfiguration
		System.String m_appIdentifier2 = m_peerConfiguration2.m_appIdentifier

		netOutgoingMessage.Write(m_appIdentifier2) //(String source)
		Lidgren.Network.NetPeer m_peer2 = this.m_peer
		System.Int64 m_uniqueIdentifier = m_peer2.m_uniqueIdentifier

		netOutgoingMessage.Write(m_uniqueIdentifier) //(UInt64 source)
		ulong local16 = 0

		netOutgoingMessage.Write(local16) //(Single source)

		this.WriteLocalHail(netOutgoingMessage) //(NetOutgoingMessage om)
		Lidgren.Network.NetPeer m_peer3 = this.m_peer
		System.Net.IPEndPoint m_remoteEndPoint = this.m_remoteEndPoint

		m_peer3.SendLibrary(netOutgoingMessage, m_remoteEndPoint) //(NetOutgoingMessage msg, IPEndPoint recipient)
		this.m_connectRequested = False
		System.Int32 1 = 1

		this.SetStatus(1, "Locally requested connect") //(NetConnectionStatus status, String reason)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void SendConnectResponse(System.Double now, System.Boolean onLibraryThread)
		Lidgren.Network.NetPeerConfiguration m_peerConfiguration = this.m_peerConfiguration
		Lidgren.Network.NetPeer m_peer = this.m_peer
		System.String m_appIdentifier = m_peerConfiguration.m_appIdentifier
		Lidgren.Network.NetOutgoingMessage m_localHailMessage = this.m_localHailMessage
		System.Int32 m_stringLength = m_appIdentifier.m_stringLength

		if (m_localHailMessage == 0)
		else
		    System.Int32 m_bitLength = m_localHailMessage.m_bitLength
		    m_bitLength += 7
		endif
        
		m_stringLength += 13
		m_stringLength += m_bitLength

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = m_peer.CreateMessage(m_stringLength) //(Int32 initialCapacity)
		netOutgoingMessage.m_messageType = 132
		Lidgren.Network.NetPeerConfiguration m_peerConfiguration2 = this.m_peerConfiguration
		System.String m_appIdentifier2 = m_peerConfiguration2.m_appIdentifier

		netOutgoingMessage.Write(m_appIdentifier2) //(String source)
		Lidgren.Network.NetPeer m_peer2 = this.m_peer
		System.Int64 m_uniqueIdentifier = m_peer2.m_uniqueIdentifier

		netOutgoingMessage.Write(m_uniqueIdentifier) //(UInt64 source)
		ulong local17 = 0

		netOutgoingMessage.Write(local17) //(Single source)

		System.Int32 int32 = System.Threading.Interlocked.Increment()

		this.WriteLocalHail(netOutgoingMessage) //(NetOutgoingMessage om)
		Lidgren.Network.NetPeer m_peer3 = this.m_peer

		if (onLibraryThread != False)
            goto INSN_1850BDAAE
        endif
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<System.Net.IPEndPoint,Lidgren.Network.NetOutgoingMessage>> m_unsentUnconnectedMessages = m_peer3.m_unsentUnconnectedMessages
		ulong local24 = 0
		System.Net.IPEndPoint m_remoteEndPoint = this.m_remoteEndPoint

		..ctor(m_remoteEndPoint, netOutgoingMessage) //(A item1, B item2)

		m_unsentUnconnectedMessages.Enqueue(local24) //(T item)

		INSN_1850BDAAE:
		System.Net.IPEndPoint m_remoteEndPoint2 = this.m_remoteEndPoint

		m_unsentUnconnectedMessages.SendLibrary(netOutgoingMessage, m_remoteEndPoint2) //(NetOutgoingMessage msg, IPEndPoint recipient)
		System.Int32 4 = 4

		this.SetStatus(4, "Remotely requested connect") //(NetConnectionStatus status, String reason)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void SendDisconnect(System.String reason, System.Boolean onLibraryThread)
		Lidgren.Network.NetPeer m_peer = this.m_peer

		[instruction error - managed method being called is null]

		if ( == 0)
		    System.Int32 m_stringLength = reason.m_stringLength
		    m_stringLength += 2
		else
		    System.Int64 local6 = 1
		endif
        

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = m_peer.CreateMessage(local6) //(Int32 initialCapacity)

		netOutgoingMessage.Write(reason) //(String source)
		netOutgoingMessage.m_messageType = 135

		System.Int32 int32 = System.Threading.Interlocked.Increment()
		Lidgren.Network.NetPeer m_peer2 = this.m_peer

		if (onLibraryThread != False)
            goto INSN_1850BDEDA
        endif
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<System.Net.IPEndPoint,Lidgren.Network.NetOutgoingMessage>> m_unsentUnconnectedMessages = m_peer2.m_unsentUnconnectedMessages
		ulong local14 = 0
		System.Net.IPEndPoint m_remoteEndPoint = this.m_remoteEndPoint

		..ctor(m_remoteEndPoint, netOutgoingMessage) //(A item1, B item2)

		m_unsentUnconnectedMessages.Enqueue(local14) //(T item)
		return

		INSN_1850BDEDA:

		m_unsentUnconnectedMessages.SendLibrary()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void WriteLocalHail(Lidgren.Network.NetOutgoingMessage om)
		Lidgren.Network.NetOutgoingMessage m_localHailMessage = this.m_localHailMessage

		if (m_localHailMessage != 0)
		    System.Byte[] m_data = m_localHailMessage.m_data

		    if (m_data != 0)
		        System.Int32 m_bitLength = m_localHailMessage.m_bitLength
		        m_bitLength += 7
		        Lidgren.Network.NetPeerConfiguration m_peerConfiguration = this.m_peerConfiguration
		        System.Int32 m_bitLength2 = om.m_bitLength
		        System.Int32 m_maximumTransmissionUnit = m_peerConfiguration.m_maximumTransmissionUnit
		        m_bitLength2 += 7

		        if (m_data > m_bitLength)
		            Lidgren.Network.NetPeer m_peer = this.m_peer
		            m_maximumTransmissionUnit -= m_bitLength2

		            System.String string = .ToString()

		            System.String string2 = System.String.Concat("Hail message too large; can maximally be ", string) //(String str0, String str1)

		            m_peer.LogError(string2) //(String message)
		        endif
                
		        System.Int32 m_bitLength3 = m_localHailMessage.m_bitLength
		        ulong local17 = 0
		        System.Byte[] m_data2 = m_localHailMessage.m_data
		        m_bitLength3 += 7

		        om.Write(m_data2, local17, m_bitLength3) //(Byte[] source, Int32 offsetInBytes, Int32 numberOfBytes)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void SendConnectionEstablished()
		Lidgren.Network.NetPeer m_peer = this.m_peer
		System.Int32 4 = 4

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = m_peer.CreateMessage(4) //(Int32 initialCapacity)
		netOutgoingMessage.m_messageType = 133
		ulong local4 = 0

		System.Double now = Lidgren.Network.NetTime.Now
		ulong local6 = 0

		netOutgoingMessage.Write(local6) //(Single source)
		Lidgren.Network.NetPeer m_peer2 = this.m_peer
		System.Net.IPEndPoint m_remoteEndPoint = this.m_remoteEndPoint

		m_peer2.SendLibrary(netOutgoingMessage, m_remoteEndPoint) //(NetOutgoingMessage msg, IPEndPoint recipient)
		this.m_handshakeAttempts = 0

		this.InitializePing()

		if (this.m_status != 5)
		    System.Int64 m_remoteUniqueIdentifier = this.m_remoteUniqueIdentifier

		    System.String string = Lidgren.Network.NetUtility.ToHexString(m_remoteUniqueIdentifier) //(Int64 data)

		    System.String string2 = System.String.Concat("Connected to ", string) //(String str0, String str1)
		    System.Int32 5 = 5

		    this.SetStatus(5, string2) //(NetConnectionStatus status, String reason)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void ReceivedHandshake(System.Double now, Lidgren.Network.NetMessageType tp, System.Int32 ptr, System.Int32 payloadLength)
		. = 18446744073709551614
		ulong local5 = 0

		if (tp <= constant8)
		    tp += constant9
		    Lidgren.Network.NetConnectionStatus m_status = this.m_status

		    if (m_status == 2)
                goto INSN_1850BCA33
            endif

		    if (m_status == 3)
                goto INSN_1850BCA12
            endif

		    if (m_status == 4)
		        System.Int64 local9 = 1

		        this.SendConnectResponse(now, local9) //(Double now, Boolean onLibraryThread)
		    endif
            
		    return

		    INSN_1850BCA12:
		    Lidgren.Network.NetPeer m_peer = this.m_peer

		    m_peer.LogWarning("Ignoring multiple Connect() most likely due to a delayed Approval") //(String message)

		    INSN_1850BCA33:

		    System.Boolean boolean = this.ValidateHandshakeData()

		    if (boolean != False)

		        if (local5 != 0)
                    goto INSN_1850BCA70
                endif
		        this.m_remoteHailMessage = local5

		        INSN_1850BCA70:
		        Lidgren.Network.NetPeer m_peer2 = this.m_peer
		        System.Int32 8 = 8

		        Lidgren.Network.NetIncomingMessage netIncomingMessage = m_peer2.CreateIncomingMessage()
		        this.m_remoteHailMessage = netIncomingMessage
		          = local5.
		        this.m_remoteHailMessage = netIncomingMessage

		        .InternalEnsureBufferSize()
		        Lidgren.Network.NetPeerConfiguration m_peerConfiguration = this.m_peerConfiguration
		        Lidgren.Network.NetIncomingMessageType m_disabledTypes = m_peerConfiguration.m_disabledTypes

		        if (m_disabledTypes != 1)
		            Lidgren.Network.NetPeer m_peer3 = this.m_peer

		            if (m_disabledTypes != 0)
                        goto INSN_1850BCAFD
                    endif

		            INSN_1850BCAFD:
		              = m_disabledTypes.
		            local5 += 7
		            System.Int32 4 = 4

		            Lidgren.Network.NetIncomingMessage netIncomingMessage2 = m_peer3.CreateIncomingMessage(4, local5) //(NetIncomingMessageType tp, Int32 minimumByteSize)
		            netIncomingMessage2.m_senderConnection = this
		            System.Net.IPEndPoint m_remoteEndPoint = this.m_remoteEndPoint
		            netIncomingMessage2.m_senderEndPoint = m_remoteEndPoint

		            if (m_remoteEndPoint == 0)
                        goto INSN_1850BCB79
                    endif
		            System.Int32 m_Port = m_remoteEndPoint.m_Port
		            m_Port += 7

		            netIncomingMessage2.Write()

		            INSN_1850BCB79:
		            System.Int32 3 = 3

		            this.SetStatus(3, "Awaiting approval") //(NetConnectionStatus status, String reason)
		            Lidgren.Network.NetPeer m_peer4 = this.m_peer

		            m_peer4.ReleaseMessage(netIncomingMessage2) //(NetIncomingMessage msg)

		            this.HandleConnectResponse()
		            Lidgren.Network.NetConnectionStatus m_status2 = this.m_status

		            if (m_status2 > 7)
                        goto INSN_1850BC9F6
                    endif
		            this += netIncomingMessage2
		            Lidgren.Network.NetPeer m_peer5 = this.m_peer
		            Lidgren.Network.NetIncomingMessage m_readHelperMessage = m_peer5.m_readHelperMessage
		             += constant24
		            m_readHelperMessage.m_bitLength = 0
		            Lidgren.Network.NetIncomingMessage m_readHelperMessage2 = m_peer5.m_readHelperMessage
		            m_readHelperMessage2.m_readPosition = m_status2
		            Lidgren.Network.NetIncomingMessage m_readHelperMessage3 = m_peer5.m_readHelperMessage

		            System.Single single = m_readHelperMessage3.ReadSingle()

		            this.InitializeRemoteTimeOffset(single) //(Single remoteSendTime)
		            Lidgren.Network.NetPeer m_peer6 = this.m_peer

		            m_peer6.AcceptConnection(this) //(NetConnection conn)

		            this.InitializePing()
		            System.Int64 m_remoteUniqueIdentifier = this.m_remoteUniqueIdentifier

		            System.String string = Lidgren.Network.NetUtility.ToHexString(m_remoteUniqueIdentifier) //(Int64 data)

		            System.String string2 = System.String.Concat("Connected to ", string) //(String str0, String str1)
		            System.Int32 5 = 5

		            this.SetStatus(5, string2) //(NetConnectionStatus status, String reason)
		            Lidgren.Network.NetPeer m_peer7 = this.m_peer
		            Lidgren.Network.NetIncomingMessage m_readHelperMessage4 = m_peer7.m_readHelperMessage
		             += m_remoteUniqueIdentifier
		            m_readHelperMessage4.m_bitLength = 0
		            Lidgren.Network.NetIncomingMessage m_readHelperMessage5 = m_peer7.m_readHelperMessage
		            m_readHelperMessage5.m_readPosition = "Ouch"
		            Lidgren.Network.NetIncomingMessage m_readHelperMessage6 = m_peer7.m_readHelperMessage

		            System.String string3 = m_readHelperMessage6.ReadString()
		            ulong local56 = 0

		            .ExecuteDisconnect(string3, local56) //(String reason, Boolean sendByeMessage)

		            .HandleIncomingDiscoveryRequest()

		            .HandleIncomingDiscoveryResponse()
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void HandleConnectResponse(System.Double now, Lidgren.Network.NetMessageType tp, System.Int32 ptr, System.Int32 payloadLength)
		Lidgren.Network.NetConnectionStatus m_status = this.m_status
		ulong local6 = 0

		if (m_status <= 7)
		     += constant2

		    System.Boolean boolean = this.ValidateHandshakeData()

		    if (boolean != False)

		        if (local6 == 0)
		            this.m_remoteHailMessage = local6
		        else
		            Lidgren.Network.NetPeer m_peer = this.m_peer
		            System.Int32 8 = 8

		            Lidgren.Network.NetIncomingMessage netIncomingMessage = m_peer.CreateIncomingMessage()
		            this.m_remoteHailMessage = netIncomingMessage
		            Lidgren.Network.NetIncomingMessage m_remoteHailMessage = this.m_remoteHailMessage
		              = local6.
		            m_remoteHailMessage.m_bitLength = netIncomingMessage

		            m_remoteHailMessage.InternalEnsureBufferSize()
		        endif
                
		        Lidgren.Network.NetPeer m_peer2 = this.m_peer

		        m_peer2.AcceptConnection(this) //(NetConnection conn)

		        this.SendConnectionEstablished()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Boolean ValidateHandshakeData(System.Int32 ptr, System.Int32 payloadLength, System.Byte[]& hail)
		Lidgren.Network.NetPeer m_peer = this.m_peer
		Lidgren.Network.NetIncomingMessage m_readHelperMessage = m_peer.m_readHelperMessage
		m_readHelperMessage.m_bitLength = "Wrong application identifier!"
		Lidgren.Network.NetIncomingMessage m_readHelperMessage2 = m_peer.m_readHelperMessage
		m_readHelperMessage2.m_readPosition = "Wrong application identifier!"
		Lidgren.Network.NetIncomingMessage m_readHelperMessage3 = m_peer.m_readHelperMessage

		System.String string = m_readHelperMessage3.ReadString()
		System.Int32 m_readPosition = m_readHelperMessage3.m_readPosition
		System.Int32 32 = 32
		System.Byte[] m_data = m_readHelperMessage3.m_data

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, 32, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Int32 m_readPosition2 = m_readHelperMessage3.m_readPosition
		m_readPosition2 += 32
		m_readHelperMessage3.m_readPosition = m_readPosition2
		System.Int32 32 = 32
		System.Byte[] m_data2 = m_readHelperMessage3.m_data

		System.UInt32 uInt322 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data2, 32, m_readPosition2) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		uInt322 += uInt32
		ulong local20 = 0

		System.Single single = m_readHelperMessage3.ReadSingle()

		this.InitializeRemoteTimeOffset(single) //(Single remoteSendTime)
		System.Int32 m_readPosition3 = m_readHelperMessage3.m_readPosition
		m_readPosition3 += local20
		ptr -= m_readPosition3
		ptr += payloadLength

		if (ptr > 0)

		    System.Byte[] byteArray = m_readHelperMessage3.ReadBytes(ptr) //(Int32 numberOfBytes)
		    hail.m_value = byteArray
		endif
        
		Lidgren.Network.NetPeer m_peer2 = this.m_peer
		Lidgren.Network.NetPeerConfiguration m_configuration = m_peer2.m_configuration
		System.String m_appIdentifier = m_configuration.m_appIdentifier

		System.Boolean boolean = System.String.op_Inequality(string, m_appIdentifier) //(String a, String b)

		if (boolean != False)
            goto INSN_1850BEB0D
        endif
		this.m_remoteUniqueIdentifier = uInt322
		System.Int64 local31 = 1
		return local31

		INSN_1850BEB0D:
		System.Int64 local33 = 1

		this.ExecuteDisconnect("Wrong application identifier!", local33) //(String reason, Boolean sendByeMessage)
		System.Int64 local35 = 1

		.ExecuteDisconnect("Handshake data validation failed", local35) //(String reason, Boolean sendByeMessage)

		System.String string2 = System.String.Concat("ReadRemoteHandshakeData failed: ", "Handshake data validation failed") //(String str0, String str1)

		this.LogWarning(string2) //(String message)
		ulong local39 = 0
		return local39
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void Disconnect(System.String byeMessage)
		Lidgren.Network.NetConnectionStatus m_status = this.m_status

		if (m_status != 0)

		    if (m_status != 7)
		        this.m_disconnectMessage = byeMessage
		        Lidgren.Network.NetConnectionStatus m_status2 = this.m_status

		        if (m_status2 != 7)

		            if (m_status2 != 0)
		                System.Int32 6 = 6

		                this.SetStatus(6, byeMessage) //(NetConnectionStatus status, String reason)
		            endif
                    
		            this.m_handshakeAttempts = 0
		            this.m_disconnectRequested = True
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Single get_AverageRoundtripTime()
		return 



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void InitializeRemoteTimeOffset(System.Single remoteSendTime)
		ulong local3 = 0

		System.Double now = Lidgren.Network.NetTime.Now
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void InitializePing()
		ulong local1 = 0

		System.Double now = Lidgren.Network.NetTime.Now
		Lidgren.Network.NetPeerConfiguration m_peerConfiguration = this.m_peerConfiguration

		this.SendPing()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void SendPing()
		ulong local2 = 0

		System.Double now = Lidgren.Network.NetTime.Now
		Lidgren.Network.NetPeer m_peer = this.m_peer
		System.Int32 1 = 1

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = m_peer.CreateMessage(1) //(Int32 initialCapacity)
		System.Int32 m_sentPingNumber = this.m_sentPingNumber

		netOutgoingMessage.Write(m_sentPingNumber) //(Byte source)
		netOutgoingMessage.m_messageType = 129
		Lidgren.Network.NetPeer m_peer2 = this.m_peer
		System.Byte[] m_sendBuffer = m_peer2.m_sendBuffer
		ulong local11 = 0
		ulong local12 = 0

		System.Int32 int32 = netOutgoingMessage.Encode(m_sendBuffer, local12, local11) //(Byte[] intoBuffer, Int32 ptr, Int32 sequenceNumber)
		Lidgren.Network.NetPeer m_peer3 = this.m_peer

		m_peer3.SendPacket()
		Lidgren.Network.NetConnectionStatistics m_statistics = this.m_statistics
		Lidgren.Network.NetPeer m_peer4 = this.m_peer

		m_peer4.Recycle(netOutgoingMessage) //(NetOutgoingMessage msg)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void SendPong(System.Int32 pingNumber)
		Lidgren.Network.NetPeer m_peer = this.m_peer
		System.Int32 5 = 5

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = m_peer.CreateMessage(5) //(Int32 initialCapacity)

		netOutgoingMessage.Write(pingNumber) //(Byte source)
		ulong local7 = 0

		System.Double now = Lidgren.Network.NetTime.Now
		ulong local9 = 0

		netOutgoingMessage.Write(local9) //(Single source)
		netOutgoingMessage.m_messageType = 130
		Lidgren.Network.NetPeer m_peer2 = this.m_peer
		System.Byte[] m_sendBuffer = m_peer2.m_sendBuffer
		ulong local13 = 0
		ulong local14 = 0

		System.Int32 int32 = netOutgoingMessage.Encode(m_sendBuffer, local14, local13) //(Byte[] intoBuffer, Int32 ptr, Int32 sequenceNumber)
		Lidgren.Network.NetPeer m_peer3 = this.m_peer
		pingNumber = int32

		m_peer3.SendPacket()
		Lidgren.Network.NetConnectionStatistics m_statistics = this.m_statistics
		Lidgren.Network.NetPeer m_peer4 = this.m_peer

		m_peer4.Recycle(netOutgoingMessage) //(NetOutgoingMessage msg)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void ReceivedPong(System.Double now, System.Int32 pongNumber, System.Single remoteSendTime)

		if (pongNumber == this.m_sentPingNumber)
		    Lidgren.Network.NetPeerConfiguration m_peerConfiguration = this.m_peerConfiguration

		    if (m_peerConfiguration <= 0)
		        System.Int32 m_sentPingNumber = this.m_sentPingNumber
		        System.Int32 local9 = m_sentPingNumber - 1
		    else
		    endif
            
		    ulong local10 = 0
		    Lidgren.Network.NetSenderChannelBase[] m_sendChannels = this.m_sendChannels
		    ulong local12 = 0
		    System.Int32 length = m_sendChannels.Length

		    if (local12 >= length)
                goto INSN_1850BD822
            endif
		    Lidgren.Network.NetSenderChannelBase netSenderChannelBase = m_sendChannels[local10]

		    if (netSenderChannelBase == 0)
                goto INSN_1850BD81C
            endif

		    if (netSenderChannelBase == 0)
                goto INSN_1850BD81C
            endif

		    INSN_1850BD81C:
		    local10 += 1

		    INSN_1850BD822:
		    Lidgren.Network.NetPeer m_peer = this.m_peer
		    Lidgren.Network.NetPeerConfiguration m_configuration = m_peer.m_configuration
		    Lidgren.Network.NetIncomingMessageType m_disabledTypes = m_configuration.m_disabledTypes

		    if (m_disabledTypes == 1)
                goto INSN_1850BD8BC
            endif
		    System.Int32 4 = 4

		    Lidgren.Network.NetIncomingMessage netIncomingMessage = m_peer.CreateIncomingMessage(0x1000, 4) //(NetIncomingMessageType tp, Int32 minimumByteSize)
		    netIncomingMessage.m_senderConnection = this
		    System.Net.IPEndPoint m_remoteEndPoint = this.m_remoteEndPoint
		    netIncomingMessage.m_senderEndPoint = m_remoteEndPoint
		    ulong local22 = 0

		    netIncomingMessage.Write(local22) //(Single source)
		    Lidgren.Network.NetPeer m_peer2 = this.m_peer

		    m_peer2.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)

		    INSN_1850BD8BC:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void InitExpandMTU(System.Double now)
		Lidgren.Network.NetPeerConfiguration m_peerConfiguration = this.m_peerConfiguration
		this.m_largestSuccessfulMTU = 512
		this.m_smallestFailedMTU = 4294967295
		System.Int32 m_maximumTransmissionUnit = m_peerConfiguration.m_maximumTransmissionUnit
		this.m_currentMTU = m_maximumTransmissionUnit
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void MTUExpansionHeartbeat(System.Double now)
		Lidgren.Network.NetConnection/ExpandMTUStatus m_expandMTUStatus = this.m_expandMTUStatus

		if (m_expandMTUStatus != 2)
		    Lidgren.Network.NetPeerConfiguration m_peerConfiguration = this.m_peerConfiguration

		    if (m_expandMTUStatus != 0)

		        if (m_peerConfiguration > 0)

		            if (this.m_mtuAttemptFails == 3)
                        goto INSN_1850BC692
                    endif
		            System.Int32 m_lastSentMTUAttemptSize = this.m_lastSentMTUAttemptSize
		            this.m_smallestFailedMTU = m_lastSentMTUAttemptSize

		            this.ExpandMTU(now) //(Double now)
		            return
		        endif
                

		        if (m_peerConfiguration.m_autoExpandMTU == False)
                    goto INSN_1850BC692
                endif

		        this.ExpandMTU(now) //(Double now)
		        return
		    endif
            
		    return

		    INSN_1850BC692:
		    this.m_expandMTUStatus = 2

		    if ( == 0)
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void ExpandMTU(System.Double now)
		System.Int32 m_smallestFailedMTU = this.m_smallestFailedMTU
		System.Int64 local3 = 0x1FFE
		ulong local4 = 0

		if (m_smallestFailedMTU != -1)
		else
		endif
        
		System.Int32 m_largestSuccessfulMTU = this.m_largestSuccessfulMTU

		if (local3 == m_largestSuccessfulMTU)
            goto INSN_1850BBC0F
        endif
		Lidgren.Network.NetPeer m_peer = this.m_peer

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = m_peer.CreateMessage(local3) //(Int32 initialCapacity)
		System.Byte[] local9 = new System.Byte[8190]

		netOutgoingMessage.Write(local9) //(Byte[] source)
		netOutgoingMessage.m_messageType = 140
		Lidgren.Network.NetPeer m_peer2 = this.m_peer
		System.Byte[] m_sendBuffer = m_peer2.m_sendBuffer
		ulong local13 = 0
		ulong local14 = 0

		System.Int32 int32 = netOutgoingMessage.Encode(m_sendBuffer, local14, local13) //(Byte[] intoBuffer, Int32 ptr, Int32 sequenceNumber)
		Lidgren.Network.NetPeer m_peer3 = this.m_peer
		System.Net.IPEndPoint m_remoteEndPoint = this.m_remoteEndPoint

		System.Boolean boolean = m_peer3.SendMTUPacket(int32, m_remoteEndPoint) //(Int32 numBytes, IPEndPoint target)

		if (boolean != False)
            goto INSN_1850BBBA5
        endif
		System.Int32 m_smallestFailedMTU2 = this.m_smallestFailedMTU

		if (m_smallestFailedMTU2 == -1)
            goto INSN_1850BBB68
        endif

		if (local3 < m_smallestFailedMTU2)
		endwhile
        
		goto INSN_1850BBA82
        
		System.Int32 m_mtuAttemptFails = this.m_mtuAttemptFails
		Lidgren.Network.NetPeerConfiguration m_peerConfiguration = this.m_peerConfiguration
		m_mtuAttemptFails += 1
		this.m_smallestFailedMTU = local3
		this.m_mtuAttemptFails = m_mtuAttemptFails

		if (this.m_expandMTUStatus == 2)
            goto INSN_1850BBBDD
        endif
		System.Int32 m_largestSuccessfulMTU2 = this.m_largestSuccessfulMTU

		INSN_1850BBBA5:
		Lidgren.Network.NetConnectionStatistics m_statistics = this.m_statistics
		this.m_lastSentMTUAttemptSize = local3
		Lidgren.Network.NetPeer m_peer4 = this.m_peer

		m_peer4.Recycle(netOutgoingMessage) //(NetOutgoingMessage msg)

		INSN_1850BBBDD:
		return

		INSN_1850BBC0F:
		. = 2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void SendExpandMTU(System.Double now, System.Int32 size)
		Lidgren.Network.NetPeer m_peer = this.m_peer

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = m_peer.CreateMessage(size) //(Int32 initialCapacity)
		System.Byte[] local6 = new System.Byte[size]

		netOutgoingMessage.Write(local6) //(Byte[] source)
		netOutgoingMessage.m_messageType = 140
		Lidgren.Network.NetPeer m_peer2 = this.m_peer
		System.Byte[] m_sendBuffer = m_peer2.m_sendBuffer
		ulong local10 = 0
		ulong local11 = 0

		System.Int32 int32 = netOutgoingMessage.Encode(m_sendBuffer, local11, local10) //(Byte[] intoBuffer, Int32 ptr, Int32 sequenceNumber)
		Lidgren.Network.NetPeer m_peer3 = this.m_peer
		System.Net.IPEndPoint m_remoteEndPoint = this.m_remoteEndPoint

		System.Boolean boolean = m_peer3.SendMTUPacket(int32, m_remoteEndPoint) //(Int32 numBytes, IPEndPoint target)

		if (boolean != False)
		    Lidgren.Network.NetConnectionStatistics m_statistics = this.m_statistics
		    this.m_lastSentMTUAttemptSize = size
		    Lidgren.Network.NetPeer m_peer4 = this.m_peer

		    m_peer4.Recycle(netOutgoingMessage) //(NetOutgoingMessage msg)
		    return
		endif
        
		System.Int32 m_smallestFailedMTU = this.m_smallestFailedMTU

		if (m_smallestFailedMTU == -1)
            goto INSN_1850BE03C
        endif

		if (size >= m_smallestFailedMTU)
            goto INSN_1850BE061
        endif

		INSN_1850BE03C:
		System.Int32 m_mtuAttemptFails = this.m_mtuAttemptFails
		Lidgren.Network.NetPeerConfiguration m_peerConfiguration = this.m_peerConfiguration
		m_mtuAttemptFails += 1
		this.m_smallestFailedMTU = size
		this.m_mtuAttemptFails = m_mtuAttemptFails

		if (m_mtuAttemptFails >= m_peerConfiguration.m_expandMTUFailAttempts)
            goto INSN_1850BE071
        endif

		INSN_1850BE061:

		this.ExpandMTU(now) //(Double now)

		INSN_1850BE071:

		if (this.m_expandMTUStatus != 2)
		    System.Int32 m_largestSuccessfulMTU = this.m_largestSuccessfulMTU
		    this.m_currentMTU = m_largestSuccessfulMTU
		    this.m_expandMTUStatus = 2

		    if (this == 0)
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void FinalizeMTU(System.Int32 size)

		if (this.m_expandMTUStatus != 2)
		    this.m_expandMTUStatus = 2
		    this.m_currentMTU = size
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void SendMTUSuccess(System.Int32 size)
		Lidgren.Network.NetPeer m_peer = this.m_peer
		System.Int32 4 = 4

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = m_peer.CreateMessage(4) //(Int32 initialCapacity)
		System.Byte[] m_data = netOutgoingMessage.m_data

		if (m_data != 0)

		    if (m_data.Length < 4)
		         += 4

		        System.Array.Resize<System.Byte>()
		    else
		         += 4
		        System.Byte[] local8 = new System.Byte[0]
		        netOutgoingMessage.m_data = local8
		    endif
            
		    System.Int32 m_bitLength = netOutgoingMessage.m_bitLength
		    System.Int64 local10 = 32
		    System.Byte[] m_data2 = netOutgoingMessage.m_data

		    System.Int32 int32 = Lidgren.Network.NetBitWriter.WriteUInt32(size, local10, m_data2, m_bitLength) //(UInt32 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    netOutgoingMessage.m_messageType = 141
		    Lidgren.Network.NetPeer m_peer2 = this.m_peer
		    System.Byte[] m_sendBuffer = m_peer2.m_sendBuffer
		    ulong local16 = 0
		    ulong local17 = 0

		    System.Int32 int322 = netOutgoingMessage.Encode(m_sendBuffer, local17, local16) //(Byte[] intoBuffer, Int32 ptr, Int32 sequenceNumber)
		    Lidgren.Network.NetPeer m_peer3 = this.m_peer
		    local6 = int322

		    m_peer3.SendPacket()
		    Lidgren.Network.NetPeer m_peer4 = this.m_peer

		    m_peer4.Recycle(netOutgoingMessage) //(NetOutgoingMessage msg)
		    Lidgren.Network.NetConnectionStatistics m_statistics = this.m_statistics
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void HandleExpandMTUSuccess(System.Double now, System.Int32 size)

		if (size > this.m_largestSuccessfulMTU)
		    this.m_largestSuccessfulMTU = size
		endif
        
		this.m_currentMTU = size

		this.ExpandMTU(now) //(Double now)
		return
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	Lidgren.Network.NetPeer get_Peer()
		Lidgren.Network.NetPeer m_peer = this.m_peer
		return m_peer



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	Lidgren.Network.NetConnectionStatus get_Status()
		Lidgren.Network.NetConnectionStatus m_visibleStatus = this.m_visibleStatus
		return m_visibleStatus



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	Lidgren.Network.NetConnectionStatus get_ActualStatus()
		Lidgren.Network.NetConnectionStatus m_status = this.m_status
		return m_status



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Net.IPEndPoint get_RemoteEndPoint()
		System.Net.IPEndPoint m_remoteEndPoint = this.m_remoteEndPoint
		return m_remoteEndPoint



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Double GetResendDelay()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void .ctor(Lidgren.Network.NetPeer peer, System.Net.IPEndPoint remoteEndPoint)
		this.m_timeoutDeadline = 0x7FEFFFFFFFFFFFFF

		base..ctor()
		this.m_peer = peer
		Lidgren.Network.NetPeer m_peer = this.m_peer
		Lidgren.Network.NetPeerConfiguration m_configuration = m_peer.m_configuration
		this.m_peerConfiguration = m_configuration
		ulong local6 = 0
		this.m_remoteEndPoint = remoteEndPoint
		this.m_status = local6
		this.m_visibleStatus = local6
		System.Int32 99 = 99
		Lidgren.Network.NetSenderChannelBase[] local7 = new Lidgren.Network.NetSenderChannelBase[0]
		this.m_sendChannels = local7
		System.Int32 99 = 99
		Lidgren.Network.NetReceiverChannelBase[] local8 = new Lidgren.Network.NetReceiverChannelBase[0]
		this.m_receiveChannels = local8
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>> netQueue = new Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>>()
		System.Int32 4 = 4

		netQueue..ctor(4) //(Int32 initialCapacity)
		this.m_queuedOutgoingAcks = netQueue
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>> netQueue2 = new Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>>()
		System.Int32 4 = 4

		netQueue2..ctor(4) //(Int32 initialCapacity)
		this.m_queuedIncomingAcks = netQueue2
		Lidgren.Network.NetConnectionStatistics netConnectionStatistics = new Lidgren.Network.NetConnectionStatistics()

		netConnectionStatistics..ctor()
		netConnectionStatistics.m_connection = this
		netConnectionStatistics.m_sentPackets = local6
		netConnectionStatistics.m_receivedPackets = local6
		netConnectionStatistics.m_sentMessages = local6
		netConnectionStatistics.m_receivedMessages = local6
		netConnectionStatistics.m_receivedFragments = local6
		netConnectionStatistics.m_sentBytes = local6
		netConnectionStatistics.m_receivedBytes = local6
		netConnectionStatistics.m_resentMessagesDueToDelay = local6
		netConnectionStatistics.m_resentMessagesDueToHole = local6
		this.m_statistics = netConnectionStatistics
		this.m_averageRoundtripTime = 0xBFF0000000000000
		Lidgren.Network.NetPeerConfiguration m_peerConfiguration = this.m_peerConfiguration
		System.Int32 m_maximumTransmissionUnit = m_peerConfiguration.m_maximumTransmissionUnit
		this.m_currentMTU = m_maximumTransmissionUnit
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void MutateEndPoint(System.Net.IPEndPoint endPoint)
		this.m_remoteEndPoint = endPoint



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void ResetTimeout(System.Double now)
		Lidgren.Network.NetPeerConfiguration m_peerConfiguration = this.m_peerConfiguration
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void SetStatus(Lidgren.Network.NetConnectionStatus status, System.String reason)
		System.Int32 local3 = status.value__
		this.m_status = local3

		if (reason == 0)
		    System.String empty = System.String.Empty
		endif
        

		if (local3 != 5)
            goto INSN_1850BE5BB
        endif
		ulong local5 = 0

		System.Double now = Lidgren.Network.NetTime.Now
		Lidgren.Network.NetPeerConfiguration m_peerConfiguration = this.m_peerConfiguration

		INSN_1850BE5BB:
		Lidgren.Network.NetPeerConfiguration m_peerConfiguration2 = this.m_peerConfiguration
		Lidgren.Network.NetIncomingMessageType m_disabledTypes = m_peerConfiguration2.m_disabledTypes

		if (m_disabledTypes != 1)
            goto INSN_1850BE5FC
        endif
		Lidgren.Network.NetConnectionStatus m_status = this.m_status
		this.m_outputtedStatus = m_status
		this.m_visibleStatus = m_status
		return

		INSN_1850BE5FC:
		System.Int32 m_stringLength = reason.m_stringLength
		System.Boolean local14 = m_stringLength > 126
		m_stringLength += 5
		local14 += m_stringLength
		System.Int32 1 = 1

		Lidgren.Network.NetIncomingMessage netIncomingMessage = local5.CreateIncomingMessage(1, local14) //(NetIncomingMessageType tp, Int32 minimumByteSize)
		netIncomingMessage.m_senderConnection = 0
		netIncomingMessage.m_senderEndPoint = 0

		[instruction error - managed method being called is null]

		netIncomingMessage.Write(reason) //(String source)

		netIncomingMessage.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void Heartbeat(System.Double now, System.UInt32 frameCounter)
		ulong local3 = 0

		if (frameCounter == 7)

		    if (frameCounter <= 7)

		        if (this.m_status == 5)
		            Lidgren.Network.NetPeer m_peer = this.m_peer
		            Lidgren.Network.NetPeerConfiguration m_configuration = m_peer.m_configuration

		            if (m_configuration > 0)

		                this.SendPing()
		            endif
                    
		            Lidgren.Network.NetConnection/ExpandMTUStatus m_expandMTUStatus = this.m_expandMTUStatus

		            if (m_expandMTUStatus == 2)
                        goto INSN_1850BBF60
                    endif
		            Lidgren.Network.NetPeerConfiguration m_peerConfiguration = this.m_peerConfiguration

		            if (m_expandMTUStatus == 0)
                        goto INSN_1850BBF2E
                    endif

		            if (m_peerConfiguration <= 0)
                        goto INSN_1850BBF60
                    endif

		            if (this.m_mtuAttemptFails == 3)
                        goto INSN_1850BBF1C
                    endif
		            System.Int32 m_lastSentMTUAttemptSize = this.m_lastSentMTUAttemptSize
		            this.m_smallestFailedMTU = m_lastSentMTUAttemptSize

		            this.ExpandMTU(now) //(Double now)

		            INSN_1850BBF1C:
		            this.m_expandMTUStatus = 2

		            INSN_1850BBF2E:

		            if ( == local3)
                        goto INSN_1850BBF50
                    endif

		            this.ExpandMTU(now) //(Double now)

		            INSN_1850BBF50:
		            this.m_expandMTUStatus = 2
		        endif
                

		        if (this.m_disconnectRequested == local3)
                    goto INSN_1850BBFA9
                endif
		        System.Boolean m_disconnectReqSendBye = this.m_disconnectReqSendBye
		        System.String m_disconnectMessage = this.m_disconnectMessage

		        this.ExecuteDisconnect(m_disconnectMessage, m_disconnectReqSendBye) //(String reason, Boolean sendByeMessage)
		        return
		    endif
            
		endif
        
		Lidgren.Network.NetPeer m_peer2 = this.m_peer
		System.Int64 local22 = 0xAAAAAAAB

		if (frameCounter != local22)
            goto INSN_1850BC2E1
        endif
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>> m_queuedOutgoingAcks = this.m_queuedOutgoingAcks
		System.Byte[] m_sendBuffer = m_peer2.m_sendBuffer

		System.Int32 count = m_queuedOutgoingAcks.Count

		if (count <= 0)
            goto INSN_1850BC257
        endif
		  = local26 * local21
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>> m_queuedOutgoingAcks2 = this.m_queuedOutgoingAcks
		 += constant26

		System.Int32 count2 = m_queuedOutgoingAcks2.Count

		if (constant26 <= count2)
            goto INSN_1850BC063
        endif
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>> m_queuedOutgoingAcks3 = this.m_queuedOutgoingAcks

		System.Int32 count3 = m_queuedOutgoingAcks3.Count

		INSN_1850BC063:
		System.Int32 m_sendBufferWritePtr = this.m_sendBufferWritePtr
		System.Int32 local32 = m_sendBufferWritePtr + 1
		this.m_sendBufferWritePtr = local32
		m_sendBufferWritePtr. = 134
		System.Int32 m_sendBufferWritePtr2 = this.m_sendBufferWritePtr
		System.Int32 local34 = m_sendBufferWritePtr2 + 1
		this.m_sendBufferWritePtr = local34
		m_sendBufferWritePtr2. = local3
		System.Int32 m_sendBufferWritePtr3 = this.m_sendBufferWritePtr
		System.Int32 local36 = m_sendBufferWritePtr3 + 1
		this.m_sendBufferWritePtr = local36
		m_sendBufferWritePtr3. = local3
		System.Int32 m_sendBufferWritePtr4 = this.m_sendBufferWritePtr
		System.Int32 local38 = m_sendBufferWritePtr4 + 1
		this.m_sendBufferWritePtr = local38
		m_sendBufferWritePtr4. = m_sendBufferWritePtr3
		System.Int32 m_sendBufferWritePtr5 = this.m_sendBufferWritePtr
		System.Int32 local40 = m_sendBufferWritePtr5 + 1
		this.m_sendBufferWritePtr = local40
		m_sendBufferWritePtr5. = m_sendBufferWritePtr3

		if (count3 <= 0)
            goto INSN_1850BC1BD
        endif
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>> m_queuedOutgoingAcks4 = this.m_queuedOutgoingAcks

		System.Boolean boolean = m_queuedOutgoingAcks4.TryDequeue(local3) //(T& item)
		System.Int32 m_sendBufferWritePtr6 = this.m_sendBufferWritePtr
		System.Int32 local44 = m_sendBufferWritePtr6 + 1
		this.m_sendBufferWritePtr = local44
		m_sendBufferWritePtr6. = local3
		System.Int32 m_sendBufferWritePtr7 = this.m_sendBufferWritePtr
		System.Int32 local46 = m_sendBufferWritePtr7 + 1
		this.m_sendBufferWritePtr = local46
		m_sendBufferWritePtr7. = local3
		System.Int32 m_sendBufferWritePtr8 = this.m_sendBufferWritePtr
		System.Int32 local48 = m_sendBufferWritePtr8 + 1
		this.m_sendBufferWritePtr = local48
		local3 += 1
		m_sendBufferWritePtr8. = local3

		INSN_1850BC1BD:
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>> m_queuedOutgoingAcks5 = this.m_queuedOutgoingAcks

		System.Int32 count4 = m_queuedOutgoingAcks5.Count

		if (count4 <= 0)
            goto INSN_1850BC242
        endif
		Lidgren.Network.NetPeer m_peer3 = this.m_peer

		m_peer3.SendPacket()
		Lidgren.Network.NetConnectionStatistics m_statistics = this.m_statistics
		this.m_sendBufferWritePtr = local3

		INSN_1850BC242:
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>> m_queuedOutgoingAcks6 = this.m_queuedOutgoingAcks

		if (m_queuedOutgoingAcks6 != 0)
            goto INSN_1850BBFF0
        endif

		INSN_1850BC257:
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>> m_queuedIncomingAcks = this.m_queuedIncomingAcks

		System.Boolean boolean2 = m_queuedIncomingAcks.TryDequeue(local3) //(T& item)

		if (boolean2 == False)
            goto INSN_1850BC2E1
        endif
		Lidgren.Network.NetSenderChannelBase[] m_sendChannels = this.m_sendChannels
		Lidgren.Network.NetSenderChannelBase netSenderChannelBase = m_sendChannels[local3]

		if (netSenderChannelBase == 0)
            goto INSN_1850BC2D0
        endif

		netSenderChannelBase.ReceiveAcknowledge(now, local3) //(Double now, Int32 sequenceNumber)

		INSN_1850BC2D0:
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>> m_queuedIncomingAcks2 = this.m_queuedIncomingAcks

		if (m_queuedIncomingAcks2 != 0)
            goto INSN_1850BC270
        endif

		INSN_1850BC2E1:
		Lidgren.Network.NetPeer m_peer4 = this.m_peer

		if (m_peer4.m_executeFlushSendQueue == local3)
            goto INSN_1850BC38F
        endif
		Lidgren.Network.NetSenderChannelBase[] m_sendChannels2 = this.m_sendChannels
		System.Int32 length = m_sendChannels2.Length
		Lidgren.Network.NetSenderChannelBase[] m_sendChannels3 = this.m_sendChannels
		Lidgren.Network.NetSenderChannelBase netSenderChannelBase2 = m_sendChannels3[length]

		if (netSenderChannelBase2 == 0)
            goto INSN_1850BC38A
        endif

		netSenderChannelBase2.SendQueuedMessages(now) //(Double now)

		System.Boolean boolean3 = netSenderChannelBase2.NeedToSendMessages()

		if (boolean3 == False)
            goto INSN_1850BC38A
        endif
		Lidgren.Network.NetPeer m_peer5 = this.m_peer
		m_peer5.m_needFlushSendQueue = True

		INSN_1850BC38A:

		INSN_1850BC38F:
		System.Int32 m_sendBufferWritePtr9 = this.m_sendBufferWritePtr

		if (m_sendBufferWritePtr9 <= 0)
            goto INSN_1850BBF7A
        endif
		Lidgren.Network.NetPeer m_peer6 = this.m_peer

		m_peer6.SendPacket()
		Lidgren.Network.NetConnectionStatistics m_statistics2 = this.m_statistics
		this.m_sendBufferWritePtr = local3
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void QueueSendMessage(Lidgren.Network.NetOutgoingMessage om, System.Int32 seqNr)
		System.Int32 m_fragmentGroup = om.m_fragmentGroup
		ulong local5 = 0
		System.Int64 local6 = 5

		if (m_fragmentGroup != 0)
		    System.Int32 m_fragmentGroupTotalBits = om.m_fragmentGroupTotalBits
		    om += m_fragmentGroupTotalBits

		    System.Int32 fragmentationHeaderSize = Lidgren.Network.NetFragmentationHelper.GetFragmentationHeaderSize()
		    fragmentationHeaderSize += 5
		endif
        
		System.Int32 m_sendBufferWritePtr = this.m_sendBufferWritePtr
		seqNr = m_sendBufferWritePtr
		System.Int32 m_bitLength = om.m_bitLength
		m_bitLength += 7
		m_bitLength += m_sendBufferWritePtr
		m_bitLength += local6

		if (m_bitLength <= this.m_currentMTU)
            goto INSN_1850BC837
        endif

		if (m_sendBufferWritePtr <= 0)
            goto INSN_1850BC837
        endif
		System.Int32 m_sendBufferNumMessages = this.m_sendBufferNumMessages

		if (m_sendBufferNumMessages <= 0)
            goto INSN_1850BC837
        endif
		Lidgren.Network.NetPeer m_peer = this.m_peer

		m_peer.SendPacket()
		Lidgren.Network.NetConnectionStatistics m_statistics = this.m_statistics
		this.m_sendBufferWritePtr = local5

		INSN_1850BC837:
		Lidgren.Network.NetPeer m_peer2 = this.m_peer
		System.Byte[] m_sendBuffer = m_peer2.m_sendBuffer
		m_sendBufferNumMessages = seqNr

		System.Int32 int32 = om.Encode(m_sendBuffer, local5, m_sendBufferNumMessages) //(Byte[] intoBuffer, Int32 ptr, Int32 sequenceNumber)
		System.Int32 m_sendBufferNumMessages2 = this.m_sendBufferNumMessages
		m_sendBufferNumMessages2 += 1
		this.m_sendBufferWritePtr = int32
		this.m_sendBufferNumMessages = m_sendBufferNumMessages2

		if (int32 <= this.m_currentMTU)
            goto INSN_1850BC8D6
        endif
		Lidgren.Network.NetPeer m_peer3 = this.m_peer

		m_peer3.SendPacket()
		Lidgren.Network.NetConnectionStatistics m_statistics2 = this.m_statistics
		System.Int32 m_sendBufferWritePtr2 = this.m_sendBufferWritePtr
		this.m_sendBufferWritePtr = local5

		INSN_1850BC8D6:

		if (m_sendBufferWritePtr2 <= 0)
            goto INSN_1850BC8ED
        endif
		Lidgren.Network.NetPeer m_peer4 = this.m_peer
		m_peer4.m_needFlushSendQueue = True

		INSN_1850BC8ED:

		System.Int32 int322 = System.Threading.Interlocked.Decrement()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	Lidgren.Network.NetSendResult SendMessage(Lidgren.Network.NetOutgoingMessage msg, Lidgren.Network.NetDeliveryMethod method, System.Int32 sequenceChannel)
		Lidgren.Network.NetPeer m_peer = this.m_peer

		Lidgren.Network.NetSendResult netSendResult = m_peer.SendMessage(msg, this, method, sequenceChannel) //(NetOutgoingMessage msg, NetConnection recipient, NetDeliveryMethod method, Int32 sequenceChannel)
		return netSendResult
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	Lidgren.Network.NetSendResult EnqueueMessage(Lidgren.Network.NetOutgoingMessage msg, Lidgren.Network.NetDeliveryMethod method, System.Int32 sequenceChannel)

		if (this.m_status == 5)
		    msg.m_messageType = msg
		    Lidgren.Network.NetSenderChannelBase[] m_sendChannels = this.m_sendChannels
		    method += sequenceChannel
		    System.Byte local5 = method.value__
		    Lidgren.Network.NetSenderChannelBase netSenderChannelBase = m_sendChannels[local5]

		    if (netSenderChannelBase == 0)

		        Lidgren.Network.NetSenderChannelBase netSenderChannelBase2 = this.CreateSenderChannel()
		    endif
            

		    if (method <= constant8)
                goto INSN_1850BB711
            endif

		    System.Int32 encodedSize = msg.GetEncodedSize()

		    if (encodedSize <= this.m_currentMTU)
                goto INSN_1850BB711
            endif
		    Lidgren.Network.NetPeer m_peer = this.m_peer

		    m_peer.LogError("Reliable message too large! Fragmentation failure?") //(String message)

		    INSN_1850BB711:

		    Lidgren.Network.NetSendResult netSendResult = netSenderChannelBase.Enqueue(msg) //(NetOutgoingMessage message)
		    return netSendResult
		endif
        
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	Lidgren.Network.NetSenderChannelBase CreateSenderChannel(Lidgren.Network.NetMessageType tp)
		. = 18446744073709551614
		ulong local2 = 0
		Lidgren.Network.NetSenderChannelBase[] m_sendChannels = this.m_sendChannels

		System.Threading.Monitor.Enter(m_sendChannels, local2) //(Object obj, Boolean& lockTaken)

		Lidgren.Network.NetDeliveryMethod deliveryMethod = Lidgren.Network.NetUtility.GetDeliveryMethod(tp) //(NetMessageType mtp)
		Lidgren.Network.NetSenderChannelBase[] m_sendChannels2 = this.m_sendChannels
		Lidgren.Network.NetSenderChannelBase netSenderChannelBase = m_sendChannels2[tp]

		if (netSenderChannelBase == 0)

		    if (deliveryMethod <= constant13)

		        System.Int32 windowSize = Lidgren.Network.NetUtility.GetWindowSize(deliveryMethod) //(NetDeliveryMethod method)
		        Lidgren.Network.NetUnreliableSenderChannel netUnreliableSenderChannel = new Lidgren.Network.NetUnreliableSenderChannel()

		        netUnreliableSenderChannel..ctor(this, windowSize, deliveryMethod) //(NetConnection connection, Int32 windowSize, NetDeliveryMethod method)
		    else

		        if (deliveryMethod > constant19)

		            if (deliveryMethod == constant20)

		                System.Int32 windowSize2 = Lidgren.Network.NetUtility.GetWindowSize(67) //(NetDeliveryMethod method)
		                Lidgren.Network.NetReliableSenderChannel netReliableSenderChannel = new Lidgren.Network.NetReliableSenderChannel()

		                netReliableSenderChannel..ctor(this, windowSize2) //(NetConnection connection, Int32 windowSize)
		            else

		                System.Int32 windowSize3 = Lidgren.Network.NetUtility.GetWindowSize(deliveryMethod) //(NetDeliveryMethod method)
		                Lidgren.Network.NetReliableSenderChannel netReliableSenderChannel2 = new Lidgren.Network.NetReliableSenderChannel()

		                netReliableSenderChannel2..ctor(this, windowSize3) //(NetConnection connection, Int32 windowSize)
		            endif
                    
		            Lidgren.Network.NetSenderChannelBase[] m_sendChannels3 = this.m_sendChannels

		            if (netReliableSenderChannel2 == 0)
                        goto INSN_1850BB4FF
                    endif

		            if (netReliableSenderChannel2 == 0)
                        goto INSN_1850BB58A
                    endif

		            INSN_1850BB4FF:
		            m_sendChannels3[0] = netReliableSenderChannel2
		        else
		        endif
                

		        if ( == 0)
                    goto INSN_1850BB558
                endif

		        System.Threading.Monitor.Exit(m_sendChannels) //(Object obj)

		        INSN_1850BB558:

		        if (constant40 != 0)
                    goto INSN_1850BB5B8
                endif
		        return netSenderChannelBase
		        throw new System.IndexOutOfRangeException()

		        INSN_1850BB58A:
		        throw new System.IndexOutOfRangeException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1850BB5B8:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void ReceivedLibraryMessage(Lidgren.Network.NetMessageType tp, System.Int32 ptr, System.Int32 payloadLength)
		ulong local4 = 0

		System.Double now = Lidgren.Network.NetTime.Now

		if ("Connection received unhandled library message: " <= 13)
		    local4 += constant16
		    Lidgren.Network.NetPeer m_peer = this.m_peer

		    m_peer.LogError("LibraryError received by ReceivedLibraryMessage; this usually indicates a malformed message") //(String message)
		    Lidgren.Network.NetPeer m_peer2 = this.m_peer
		    System.Byte[] m_receiveBuffer = m_peer2.m_receiveBuffer
		    System.Byte local10 = m_receiveBuffer[ptr]
		    Lidgren.Network.NetPeer m_peer3 = this.m_peer
		    System.Int32 5 = 5

		    Lidgren.Network.NetOutgoingMessage netOutgoingMessage = m_peer3.CreateMessage(5) //(Int32 initialCapacity)

		    netOutgoingMessage.Write(local10) //(Byte source)
		    ulong local16 = 0

		    System.Double now2 = Lidgren.Network.NetTime.Now
		    ulong local18 = 0

		    netOutgoingMessage.Write(local18) //(Single source)
		    netOutgoingMessage.m_messageType = 130
		    Lidgren.Network.NetPeer m_peer4 = this.m_peer
		    System.Byte[] m_sendBuffer = m_peer4.m_sendBuffer
		    ulong local22 = 0
		    ulong local23 = 0
		    ulong local24 = 0

		    System.Int32 int32 = netOutgoingMessage.Encode(m_sendBuffer, local24, local23) //(Byte[] intoBuffer, Int32 ptr, Int32 sequenceNumber)
		    Lidgren.Network.NetPeer m_peer5 = this.m_peer
		    System.Int32 1 = 1

		    m_peer5.SendPacket()
		    Lidgren.Network.NetConnectionStatistics m_statistics = this.m_statistics
		    Lidgren.Network.NetPeer m_peer6 = this.m_peer

		    m_peer6.Recycle(netOutgoingMessage) //(NetOutgoingMessage msg)
		    Lidgren.Network.NetPeer m_peer7 = this.m_peer
		    Lidgren.Network.NetIncomingMessage m_readHelperMessage = m_peer7.m_readHelperMessage
		    m_readHelperMessage.m_bitLength = local12
		    Lidgren.Network.NetIncomingMessage m_readHelperMessage2 = m_peer7.m_readHelperMessage
		    m_readHelperMessage2.m_readPosition = local12
		    Lidgren.Network.NetIncomingMessage m_readHelperMessage3 = m_peer7.m_readHelperMessage
		    System.Int32 m_readPosition = m_readHelperMessage3.m_readPosition
		    System.Byte[] m_data = m_readHelperMessage3.m_data
		    System.Int32 8 = 8

		    System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)

		    System.Single single = m_readHelperMessage3.ReadSingle()
		    ulong local42 = 0

		    this.ReceivedPong(now, byte, single) //(Double now, Int32 pongNumber, Single remoteSendTime)
		    ulong local43 = 0

		    this.HandleConnectResponse()
		    ulong local44 = 0

		    if (payloadLength > 0)
		        Lidgren.Network.NetPeer m_peer8 = this.m_peer
		        System.Byte[] m_receiveBuffer2 = m_peer8.m_receiveBuffer
		        System.Int32 length = m_receiveBuffer2.Length
		        System.Byte local48 = byte + 1
		        System.Byte local49 = m_receiveBuffer2[byte]
		        Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>> m_queuedIncomingAcks = this.m_queuedIncomingAcks
		        System.Byte local51 = m_receiveBuffer2[m_peer8]
		        System.Byte local52 = m_receiveBuffer2[local48]

		        ..ctor(local49, local51) //(A item1, B item2)

		        m_queuedIncomingAcks.Enqueue(local44) //(T item)
		        local44 += 3
		    endif
            
		    return
		    Lidgren.Network.NetPeer m_peer9 = this.m_peer
		    Lidgren.Network.NetIncomingMessage m_readHelperMessage4 = m_peer9.m_readHelperMessage
		    m_readHelperMessage4.m_bitLength = byte
		    Lidgren.Network.NetIncomingMessage m_readHelperMessage5 = m_peer9.m_readHelperMessage
		    m_readHelperMessage5.m_readPosition = byte
		    Lidgren.Network.NetIncomingMessage m_readHelperMessage6 = m_peer9.m_readHelperMessage
		    this.m_disconnectRequested = True

		    System.String string = m_readHelperMessage6.ReadString()
		    this.m_disconnectMessage = string
		    this.m_disconnectReqSendBye = False
		    Lidgren.Network.NetPeer m_peer10 = this.m_peer

		    m_peer10.HandleNatIntroduction(byte) //(Int32 ptr)
		    Lidgren.Network.NetPeer m_peer11 = this.m_peer
		    System.Int32 4 = 4

		    Lidgren.Network.NetOutgoingMessage netOutgoingMessage2 = m_peer11.CreateMessage(4) //(Int32 initialCapacity)
		    System.Byte[] m_data2 = netOutgoingMessage2.m_data

		    if (m_data2 == 0)
                goto INSN_1850BD383
            endif

		    if (m_data2.Length >= 4)
                goto INSN_1850BD3A2
            endif
		     += 4

		    System.Array.Resize<System.Byte>()

		    INSN_1850BD383:
		     += 4
		    System.Byte[] local67 = new System.Byte[0]
		    netOutgoingMessage2.m_data = local67

		    INSN_1850BD3A2:
		    System.Int32 m_bitLength = netOutgoingMessage2.m_bitLength
		    ulong local69 = 0
		    System.Byte[] m_data3 = netOutgoingMessage2.m_data
		    System.Int32 32 = 32

		    System.Int32 int322 = Lidgren.Network.NetBitWriter.WriteUInt32(payloadLength, 32, m_data3, m_bitLength) //(UInt32 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    netOutgoingMessage2.m_messageType = 141
		    Lidgren.Network.NetPeer m_peer12 = this.m_peer
		    System.Byte[] m_sendBuffer2 = m_peer12.m_sendBuffer
		    ulong local74 = 0
		    ulong local75 = 0

		    System.Int32 int323 = netOutgoingMessage2.Encode(m_sendBuffer2, local75, local74) //(Byte[] intoBuffer, Int32 ptr, Int32 sequenceNumber)
		    Lidgren.Network.NetPeer m_peer13 = this.m_peer
		    local65 = int323
		    System.Int32 1 = 1

		    m_peer13.SendPacket()
		    Lidgren.Network.NetPeer m_peer14 = this.m_peer

		    m_peer14.Recycle(netOutgoingMessage2) //(NetOutgoingMessage msg)
		    Lidgren.Network.NetConnectionStatistics m_statistics2 = this.m_statistics
		    Lidgren.Network.NetPeer m_peer15 = this.m_peer
		    Lidgren.Network.NetPeerConfiguration m_configuration = m_peer15.m_configuration

		    if (m_configuration.m_autoExpandMTU != False)
		        Lidgren.Network.NetIncomingMessage m_readHelperMessage7 = m_peer15.m_readHelperMessage
		        m_readHelperMessage7.m_bitLength = m_configuration
		        Lidgren.Network.NetIncomingMessage m_readHelperMessage8 = m_peer15.m_readHelperMessage
		        m_readHelperMessage8.m_readPosition = m_configuration
		        Lidgren.Network.NetIncomingMessage m_readHelperMessage9 = m_peer15.m_readHelperMessage
		        System.Int32 m_readPosition2 = m_readHelperMessage9.m_readPosition
		        System.Byte[] m_data4 = m_readHelperMessage9.m_data
		        System.Int32 32 = 32

		        System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data4, 32, m_readPosition2) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)

		        if (uInt32 <= this.m_largestSuccessfulMTU)
                    goto INSN_1850BD4EC
                endif
		        this.m_largestSuccessfulMTU = uInt32

		        INSN_1850BD4EC:
		        this.m_currentMTU = uInt32

		        this.ExpandMTU()
		    endif
            
		    Lidgren.Network.NetPeer m_peer16 = this.m_peer

		    System.String string2 = System.String.Concat("Connection received unhandled library message: ", "Connection received unhandled library message: ") //(String str0, String str1)
		    Lidgren.Network.NetPeerConfiguration m_configuration2 = m_peer16.m_configuration
		    Lidgren.Network.NetIncomingMessageType m_disabledTypes = m_configuration2.m_disabledTypes

		    if (m_disabledTypes != 1)

		        Lidgren.Network.NetIncomingMessage netIncomingMessage = m_peer16.CreateIncomingMessage()

		        m_peer16.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void ReceivedMessage(Lidgren.Network.NetIncomingMessage msg)
		Lidgren.Network.NetReceiverChannelBase[] m_receiveChannels = this.m_receiveChannels
		Lidgren.Network.NetMessageType m_receivedMessageType = msg.m_receivedMessageType
		Lidgren.Network.NetReceiverChannelBase netReceiverChannelBase = m_receiveChannels[m_receivedMessageType]

		if (netReceiverChannelBase == 0)

		    Lidgren.Network.NetReceiverChannelBase netReceiverChannelBase2 = this.CreateReceiverChannel(m_receivedMessageType) //(NetMessageType tp)
		endif
        

		netReceiverChannelBase.ReceiveMessage(msg) //(NetIncomingMessage msg)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	Lidgren.Network.NetReceiverChannelBase CreateReceiverChannel(Lidgren.Network.NetMessageType tp)

		Lidgren.Network.NetDeliveryMethod deliveryMethod = Lidgren.Network.NetUtility.GetDeliveryMethod(tp) //(NetMessageType mtp)

		if (deliveryMethod > constant14)

		    if (deliveryMethod == constant15)
		        Lidgren.Network.NetReliableUnorderedReceiver netReliableUnorderedReceiver = new Lidgren.Network.NetReliableUnorderedReceiver()
		        System.Int32 64 = 64

		        netReliableUnorderedReceiver..ctor(this, 64) //(NetConnection connection, Int32 windowSize)
		    else

		        if (deliveryMethod == constant18)
		            Lidgren.Network.NetReliableSequencedReceiver netReliableSequencedReceiver = new Lidgren.Network.NetReliableSequencedReceiver()
		            System.Int32 64 = 64

		            netReliableSequencedReceiver..ctor(this, 64) //(NetConnection connection, Int32 windowSize)
		        else

		            if (deliveryMethod == constant21)
		                Lidgren.Network.NetReliableOrderedReceiver netReliableOrderedReceiver = new Lidgren.Network.NetReliableOrderedReceiver()

		                netReliableOrderedReceiver..ctor()
		                netReliableOrderedReceiver.m_connection = this
		                Lidgren.Network.NetPeer m_peer = this.m_peer
		                netReliableOrderedReceiver.m_peer = m_peer
		                netReliableOrderedReceiver.m_windowSize = 64
		                System.Int64 local11 = 64
		                Lidgren.Network.NetIncomingMessage[] local12 = new Lidgren.Network.NetIncomingMessage[64]
		                netReliableOrderedReceiver.m_withheldMessages = local12
		                Lidgren.Network.NetBitVector netBitVector = new Lidgren.Network.NetBitVector()

		                netBitVector..ctor()
		                System.Int64 local15 = 2
		                System.Int32[] local16 = new System.Int32[2]
		                netBitVector.m_data = local16
		                netReliableOrderedReceiver.m_earlyReceived = netBitVector
		            else

		                if (deliveryMethod == constant40)
		                    Lidgren.Network.NetUnreliableUnorderedReceiver netUnreliableUnorderedReceiver = new Lidgren.Network.NetUnreliableUnorderedReceiver()

		                    netUnreliableUnorderedReceiver..ctor(this) //(NetConnection connection)
		                else

		                    if (deliveryMethod == constant42)
		                        Lidgren.Network.NetUnreliableSequencedReceiver netUnreliableSequencedReceiver = new Lidgren.Network.NetUnreliableSequencedReceiver()

		                        netUnreliableSequencedReceiver..ctor(this) //(NetConnection connection)
		                    endif
                            
		                    Lidgren.Network.NetReceiverChannelBase[] m_receiveChannels = this.m_receiveChannels

		                    if (netUnreliableSequencedReceiver != 0)

		                        if (netUnreliableSequencedReceiver == 0)
                                    goto INSN_1850BB2AC
                                endif
		                    endif
                            
		                    netUnreliableSequencedReceiver. = netUnreliableSequencedReceiver
		                    return netUnreliableSequencedReceiver
		                endif
                        
		                Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		                netException..ctor("Unhandled NetDeliveryMethod!") //(String message)

		                INSN_1850BB2AC:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void QueueAck(Lidgren.Network.NetMessageType tp, System.Int32 sequenceNumber)
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>> m_queuedOutgoingAcks = this.m_queuedOutgoingAcks

		..ctor(tp, sequenceNumber) //(A item1, B item2)

		m_queuedOutgoingAcks.Enqueue()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.Void Shutdown(System.String reason)

		this.ExecuteDisconnect(reason, True) //(String reason, Boolean sendByeMessage)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnection
	System.String ToString()
		System.Net.IPEndPoint m_remoteEndPoint = this.m_remoteEndPoint

		if (m_remoteEndPoint != 0)

		    System.String string = m_remoteEndPoint.ToString()
		else
		    ulong local3 = 0
		endif
        

		System.String string2 = System.String.Concat("[NetConnection to ", local3, "]") //(String str0, String str1, String str2)
		return string2


