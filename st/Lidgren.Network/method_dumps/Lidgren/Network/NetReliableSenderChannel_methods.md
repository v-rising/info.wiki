Type: NetReliableSenderChannel


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableSenderChannel
	System.Boolean NeedToSendMessages()

		System.Boolean boolean = base.NeedToSendMessages()

		if (boolean == False)
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableSenderChannel
	System.Void .ctor(Lidgren.Network.NetConnection connection, System.Int32 windowSize)

		base.OnCreateForCompiler()
		this.m_connection = connection
		ulong local4 = 0
		this.m_windowSize = windowSize
		this.m_windowStart = local4
		this.m_sendStart = local4
		this.m_anyStoredResends = local4
		Lidgren.Network.NetBitVector netBitVector = new Lidgren.Network.NetBitVector()

		netBitVector..ctor()
		netBitVector.m_capacity = 1024
		System.Int32[] local7 = new System.Int32[32]
		netBitVector.m_data = local7
		this.m_receivedAcks = netBitVector
		System.Int32 m_windowSize = this.m_windowSize
		Lidgren.Network.NetStoredReliableMessage[] local9 = new Lidgren.Network.NetStoredReliableMessage[m_windowSize]
		this.m_storedMessages = local9
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> netQueue = new Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage>()

		netQueue..ctor(8) //(Int32 initialCapacity)
		this.m_queuedSends = netQueue
		Lidgren.Network.NetConnection m_connection = this.m_connection
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableSenderChannel
	System.Int32 GetAllowedSends()
		System.Int32 m_sendStart = this.m_sendStart
		m_sendStart += 1024
		m_sendStart += 1
		System.Int32 m_windowSize = this.m_windowSize
		m_windowSize -= m_sendStart
		return m_windowSize



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableSenderChannel
	System.Void Reset()
		Lidgren.Network.NetBitVector m_receivedAcks = this.m_receivedAcks
		System.Int32[] m_data = m_receivedAcks.m_data
		System.Int32 length = m_data.Length
		ulong local5 = 0

		System.Array.Clear(m_data, local5, length) //(Array array, Int32 index, Int32 length)
		m_receivedAcks.m_numBitsSet = 0
		ulong local6 = 0
		Lidgren.Network.NetStoredReliableMessage[] m_storedMessages = this.m_storedMessages
		ulong local8 = 0

		while (local6 < m_storedMessages.Length)
		    local8 += 1
		    local8 += m_storedMessages

		    local8.Reset()
		    Lidgren.Network.NetStoredReliableMessage[] m_storedMessages2 = this.m_storedMessages
		    local8 += 1
		    local6 = local8
		endwhile
        
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> m_queuedSends = this.m_queuedSends
		this.m_anyStoredResends = False

		m_queuedSends.Clear()
		this.m_windowStart = 0
		this.m_sendStart = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableSenderChannel
	Lidgren.Network.NetSendResult Enqueue(Lidgren.Network.NetOutgoingMessage message)
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> m_queuedSends = this.m_queuedSends

		m_queuedSends.Enqueue(message) //(T item)
		Lidgren.Network.NetConnection m_connection = this.m_connection
		Lidgren.Network.NetPeer m_peer = m_connection.m_peer
		m_peer.m_needFlushSendQueue = True
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> m_queuedSends2 = this.m_queuedSends

		System.Int32 count = m_queuedSends2.Count

		System.Int32 allowedSends = this.GetAllowedSends()
		System.Boolean local9 = count > allowedSends
		System.Boolean local10 = local9 + 1
		return local10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableSenderChannel
	System.Void SendQueuedMessages(System.Double now)
		Lidgren.Network.NetStoredReliableMessage[] m_storedMessages = this.m_storedMessages
		ulong local3 = 0
		this.m_anyStoredResends = local3

		while (local3 < m_storedMessages.Length)
		    Lidgren.Network.NetStoredReliableMessage local5 = m_storedMessages[local3]
		    Lidgren.Network.NetStoredReliableMessage local6 = m_storedMessages[local3]
		    Lidgren.Network.NetStoredReliableMessage local7 = m_storedMessages[local3]

		    if (local6 != 0)
		        this.m_anyStoredResends = True

		        if (local6 > 0)

		            if (local6 > 0)
		                Lidgren.Network.NetConnection m_connection = this.m_connection
		                Lidgren.Network.NetConnectionStatistics m_statistics = m_connection.m_statistics

		                System.Int32 int32 = System.Threading.Interlocked.Increment()
		                Lidgren.Network.NetConnection m_connection2 = this.m_connection

		                m_connection2.QueueSendMessage()
		                Lidgren.Network.NetStoredReliableMessage[] m_storedMessages2 = this.m_storedMessages
		                Lidgren.Network.NetStoredReliableMessage[] m_storedMessages3 = this.m_storedMessages
		            endif
                    
		            Lidgren.Network.NetStoredReliableMessage[] m_storedMessages4 = this.m_storedMessages
		            local3 += 1
		        endwhile
                

		        System.Int32 allowedSends = this.GetAllowedSends()
		        Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> m_queuedSends = this.m_queuedSends

		        System.Int32 count = m_queuedSends.Count

		        if (count <= 0)
                    goto INSN_183993916
                endif
		        Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> m_queuedSends2 = this.m_queuedSends

		        System.Boolean boolean = m_queuedSends2.TryDequeue(local3) //(T& item)

		        if (boolean == False)
                    goto INSN_183993910
                endif

		        this.ExecuteSend(now, local3) //(Double now, NetOutgoingMessage message)

		        INSN_183993910:

		        INSN_183993916:
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableSenderChannel
	System.Void ExecuteSend(System.Double now, Lidgren.Network.NetOutgoingMessage message)
		System.Int32 m_sendStart = this.m_sendStart
		System.Int32 local4 = m_sendStart + 1
		local4 += 1
		this.m_sendStart = local4

		System.Int32 int32 = System.Threading.Interlocked.Increment()
		Lidgren.Network.NetConnection m_connection = this.m_connection

		m_connection.QueueSendMessage(message, m_sendStart) //(NetOutgoingMessage om, Int32 seqNr)
		int32 = m_sendStart
		Lidgren.Network.NetStoredReliableMessage[] m_storedMessages = this.m_storedMessages
		Lidgren.Network.NetStoredReliableMessage[] m_storedMessages2 = this.m_storedMessages
		 += message
		m_storedMessages2[2] = message
		Lidgren.Network.NetStoredReliableMessage[] m_storedMessages3 = this.m_storedMessages
		Lidgren.Network.NetStoredReliableMessage[] m_storedMessages4 = this.m_storedMessages
		message. = m_sendStart
		this.m_anyStoredResends = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableSenderChannel
	System.Void DestoreMessage(System.Double now, System.Int32 storeIndex, System.Boolean& resetTimeout)
		Lidgren.Network.NetStoredReliableMessage[] m_storedMessages = this.m_storedMessages
		Lidgren.Network.NetStoredReliableMessage local5 = m_storedMessages[storeIndex]
		ulong local6 = 0

		if ( == 1)
		endif
        
		resetTimeout.m_value = local6

		System.Int32 int32 = System.Threading.Interlocked.Decrement()
		Lidgren.Network.NetConnection m_connection = this.m_connection
		Lidgren.Network.NetPeer m_peer = m_connection.m_peer

		m_peer.Recycle()
		Lidgren.Network.NetStoredReliableMessage[] m_storedMessages2 = this.m_storedMessages
		ulong local13 = 0
		storeIndex. = local13
		storeIndex. = local13
		storeIndex. = local13
		storeIndex. = local13
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableSenderChannel
	System.Void ReceiveAcknowledge(System.Double now, System.Int32 seqNr)
		System.Int32 m_windowStart = this.m_windowStart

		System.Int32 int32 = Lidgren.Network.NetUtility.RelativeSequenceNumber(seqNr, m_windowStart) //(Int32 nr, Int32 expected)

		if (int32 != 0)
		    m_windowStart = local8

		    System.Int32 int322 = Lidgren.Network.NetUtility.RelativeSequenceNumber(seqNr, m_windowStart) //(Int32 nr, Int32 expected)
		    Lidgren.Network.NetBitVector m_receivedAcks = this.m_receivedAcks
		    m_windowStart = seqNr

		    System.Boolean boolean = m_receivedAcks.Get(m_windowStart) //(Int32 bitIndex)

		    if (boolean == False)
		        Lidgren.Network.NetBitVector m_receivedAcks2 = this.m_receivedAcks
		        System.Int64 local16 = 1
		        m_windowStart = seqNr

		        m_receivedAcks2.Set(m_windowStart, local16) //(Int32 bitIndex, Boolean value)
		    endif
            
		    System.Int64 local17 = 1023
		    Lidgren.Network.NetBitVector m_receivedAcks3 = this.m_receivedAcks
		    System.Int32[] m_data = m_receivedAcks3.m_data
		    local17 += m_windowStart
		    local17 -= m_windowStart
		    System.Int64 local20 = 1

		    if ("{il2cpp array field local19->}" > local20)
                goto INSN_183993456
            endif
		    Lidgren.Network.NetStoredReliableMessage[] m_storedMessages = this.m_storedMessages

		    if ( != 1)
                goto INSN_183993456
            endif
		    Lidgren.Network.NetStoredReliableMessage local22 = m_storedMessages[local20]

		    if (m_storedMessages > 0)
                goto INSN_183993456
            endif
		    Lidgren.Network.NetStoredReliableMessage[] m_storedMessages2 = this.m_storedMessages
		    Lidgren.Network.NetConnection m_connection = this.m_connection
		    Lidgren.Network.NetConnectionStatistics m_statistics = m_connection.m_statistics

		    System.Int32 int323 = System.Threading.Interlocked.Increment()
		    Lidgren.Network.NetConnection m_connection2 = this.m_connection

		    m_connection2.QueueSendMessage()

		    INSN_183993456:

		    if (local17 != this.m_windowStart)
                goto INSN_183993330
            endif
		    return
		endif
        
		Lidgren.Network.NetBitVector m_receivedAcks4 = this.m_receivedAcks
		System.Int32 m_windowStart2 = this.m_windowStart
		ulong local33 = 0

		m_receivedAcks4.Set(m_windowStart2, local33) //(Int32 bitIndex, Boolean value)
		System.Int32 m_windowStart3 = this.m_windowStart
		ulong local35 = 0

		this.DestoreMessage()
		System.Int32 m_windowStart4 = this.m_windowStart
		m_windowStart4 += 1

		if (m_receivedAcks4 >= 0)
            goto INSN_1839934D2
        endif
		m_windowStart4 += 1

		INSN_1839934D2:
		Lidgren.Network.NetBitVector m_receivedAcks5 = this.m_receivedAcks
		m_windowStart3 = m_windowStart4
		this.m_windowStart = m_windowStart4
		System.Int32[] m_data2 = m_receivedAcks5.m_data
		m_windowStart3 += m_windowStart2
		m_windowStart3 -= m_windowStart2
		System.Int64 local39 = 1

		if ("{il2cpp array field local38->}" <= local39)
            goto INSN_1839935AD
        endif
		ulong local41 = 0
		m_windowStart2 = m_windowStart4

		m_receivedAcks5.Set(m_windowStart2, local41) //(Int32 bitIndex, Boolean value)

		this.DestoreMessage()
		System.Int32 m_windowStart5 = this.m_windowStart
		System.Boolean local44 = m_receivedAcks5 != 0
		m_windowStart5 += 1

		if (m_receivedAcks5 >= 0)
            goto INSN_183993595
        endif
		m_windowStart5 += 1

		INSN_183993595:
		this.m_windowStart = m_windowStart5
		Lidgren.Network.NetBitVector m_receivedAcks6 = this.m_receivedAcks

		INSN_1839935AD:

		if (local44 == False)
            goto INSN_18399345F
        endif
		Lidgren.Network.NetConnection m_connection3 = this.m_connection
		Lidgren.Network.NetPeerConfiguration m_peerConfiguration = m_connection3.m_peerConfiguration
		throw new System.IndexOutOfRangeException()


