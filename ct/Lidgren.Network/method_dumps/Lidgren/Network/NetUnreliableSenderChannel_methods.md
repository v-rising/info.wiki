Type: NetUnreliableSenderChannel


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUnreliableSenderChannel
	System.Void .ctor(Lidgren.Network.NetConnection connection, System.Int32 windowSize, Lidgren.Network.NetDeliveryMethod method)

		base..ctor()
		this.m_connection = connection
		ulong local5 = 0
		this.m_windowSize = windowSize
		this.m_windowStart = local5
		this.m_sendStart = local5
		Lidgren.Network.NetBitVector netBitVector = new Lidgren.Network.NetBitVector()

		netBitVector..ctor(1024) //(Int32 bitsCapacity)
		this.m_receivedAcks = netBitVector
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> netQueue = new Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage>()

		netQueue..ctor(8) //(Int32 initialCapacity)
		this.m_queuedSends = netQueue
		this.m_doFlowControl = True

		if (method == constant14)
		    Lidgren.Network.NetPeer m_peer = connection.m_peer
		    Lidgren.Network.NetPeerConfiguration m_configuration = m_peer.m_configuration

		    if (m_configuration.m_suppressUnreliableUnorderedAcks != False)
		        this.m_doFlowControl = False
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUnreliableSenderChannel
	System.Int32 GetAllowedSends()

		if (this.m_doFlowControl != False)
		    System.Int32 m_windowSize = this.m_windowSize
		    System.Int32 m_sendStart = this.m_sendStart
		    m_sendStart += 1024
		    m_windowSize -= il2cppMethodInfo
		    m_sendStart = m_windowSize
		    return m_sendStart
		endif
        
		System.Int64 local3 = 0x7FFFFFFF
		return local3



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUnreliableSenderChannel
	System.Void Reset()
		Lidgren.Network.NetBitVector m_receivedAcks = this.m_receivedAcks

		m_receivedAcks.Clear()
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> m_queuedSends = this.m_queuedSends

		m_queuedSends.Clear()
		ulong local4 = 0
		this.m_windowStart = local4
		this.m_sendStart = local4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUnreliableSenderChannel
	Lidgren.Network.NetSendResult Enqueue(Lidgren.Network.NetOutgoingMessage message)
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> m_queuedSends = this.m_queuedSends

		System.Int32 count = m_queuedSends.Count

		System.Int32 allowedSends = this.GetAllowedSends()
		System.Int32 local5 = count + 1

		System.Int32 lengthBytes = message.LengthBytes
		Lidgren.Network.NetConnection m_connection = this.m_connection

		if (lengthBytes > m_connection.m_currentMTU)
		    Lidgren.Network.NetPeerConfiguration m_peerConfiguration = m_connection.m_peerConfiguration

		    if (m_peerConfiguration.m_unreliableSizeBehaviour == 2)
                goto INSN_185E9C637
            endif
		endif
        
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> m_queuedSends2 = this.m_queuedSends

		m_queuedSends2.Enqueue(message) //(T item)
		Lidgren.Network.NetConnection m_connection2 = this.m_connection
		Lidgren.Network.NetPeer m_peer = m_connection2.m_peer
		m_peer.m_needFlushSendQueue = True
		return 1

		INSN_185E9C637:
		return 3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUnreliableSenderChannel
	System.Void SendQueuedMessages(System.Double now)

		System.Int32 allowedSends = this.GetAllowedSends()
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> m_queuedSends = this.m_queuedSends

		System.Int32 count = m_queuedSends.Count

		if (count > 0)
		    Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> m_queuedSends2 = this.m_queuedSends

		    System.Boolean boolean = m_queuedSends2.TryDequeue()

		    if (boolean != False)

		        this.ExecuteSend()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUnreliableSenderChannel
	System.Void ExecuteSend(Lidgren.Network.NetOutgoingMessage message)
		System.Int32 m_sendStart = this.m_sendStart
		System.Int32 local3 = m_sendStart + 1
		local3 += 1
		this.m_sendStart = local3
		Lidgren.Network.NetConnection m_connection = this.m_connection

		m_connection.QueueSendMessage(message, m_sendStart) //(NetOutgoingMessage om, Int32 seqNr)
		Lidgren.Network.NetConnection m_connection2 = this.m_connection
		Lidgren.Network.NetPeer m_peer = m_connection2.m_peer

		m_peer.Recycle(message) //(NetOutgoingMessage msg)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUnreliableSenderChannel
	System.Void ReceiveAcknowledge(System.Double now, System.Int32 seqNr)

		if (this.m_doFlowControl != False)
		    System.Int32 m_windowStart = this.m_windowStart
		    seqNr -= m_windowStart
		    seqNr += 1536
		    seqNr += 1
		    Lidgren.Network.NetBitVector m_receivedAcks = this.m_receivedAcks

		    if (seqNr != 0)
		        System.Int64 local6 = 1

		        m_receivedAcks.set_Bit(seqNr, local6) //(Int32 index, Boolean value)

		        if (this.m_windowStart != seqNr)
		            Lidgren.Network.NetBitVector m_receivedAcks2 = this.m_receivedAcks
		            System.Int32 m_windowStart2 = this.m_windowStart
		            ulong local10 = 0

		            m_receivedAcks2.set_Bit(m_windowStart2, local10) //(Int32 index, Boolean value)
		            System.Int32 m_windowStart3 = this.m_windowStart
		            m_windowStart3 += 1

		            if (m_receivedAcks2 < 0)
		                m_windowStart3 += 1
		            endif
                    
		            this.m_windowStart = m_windowStart3

		            if (m_windowStart3 == seqNr)
		            endif
                    
		            return
		        endif
                
		        System.Int32 m_windowStart4 = this.m_windowStart
		        ulong local14 = 0

		        m_receivedAcks.set_Bit(m_windowStart4, local14) //(Int32 index, Boolean value)
		        System.Int32 m_windowStart5 = this.m_windowStart
		        m_windowStart5 += 1

		        if (m_receivedAcks >= 0)
                    goto INSN_185E9C81A
                endif
		        m_windowStart5 += 1

		        INSN_185E9C81A:
		        this.m_windowStart = m_windowStart5
		        return
		    endif
            
		    Lidgren.Network.NetConnection m_connection = this.m_connection
		    Lidgren.Network.NetPeer m_peer = m_connection.m_peer

		    m_peer.LogWarning("SuppressUnreliableUnorderedAcks sender/receiver mismatch!") //(String message)
		    return
		    throw new System.NullReferenceException()


