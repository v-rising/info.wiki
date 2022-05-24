Type: NetReliableOrderedReceiver


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableOrderedReceiver
	System.Void .ctor(Lidgren.Network.NetConnection connection, System.Int32 windowSize)

		base..ctor()
		this.m_connection = connection
		Lidgren.Network.NetPeer m_peer = connection.m_peer
		this.m_peer = m_peer
		this.m_windowSize = windowSize
		Lidgren.Network.NetIncomingMessage[] local5 = new Lidgren.Network.NetIncomingMessage[windowSize]
		this.m_withheldMessages = local5
		Lidgren.Network.NetBitVector netBitVector = new Lidgren.Network.NetBitVector()
		ulong local7 = 0

		netBitVector..ctor()
		netBitVector.m_capacity = windowSize
		local7 += Int32[]
		System.Int32[] local8 = new System.Int32[local7]
		netBitVector.m_data = local8
		this.m_earlyReceived = netBitVector
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableOrderedReceiver
	System.Void AdvanceWindow()
		Lidgren.Network.NetBitVector m_earlyReceived = this.m_earlyReceived
		il2cppMethodInfo += il2cppMethodInfo
		il2cppMethodInfo -= il2cppMethodInfo
		System.Int32[] m_data = m_earlyReceived.m_data
		System.Int32 int32 = m_data[il2cppMethodInfo]

		if (il2cppMethodInfo < m_data.Length)
		endif
        
		System.Int32 int322 = m_data[il2cppMethodInfo]
		m_data[0] = int322
		System.Int32 m_windowStart = this.m_windowStart
		m_windowStart += 1

		if (il2cppMethodInfo >= m_data.Length)
            goto INSN_1850C942E
        endif
		m_windowStart += 1

		INSN_1850C942E:
		this.m_windowStart = m_windowStart
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableOrderedReceiver
	System.Void ReceiveMessage(Lidgren.Network.NetIncomingMessage message)
		System.Int32 m_sequenceNumber = message.m_sequenceNumber
		System.Int32 m_windowStart = this.m_windowStart

		System.Int32 int32 = Lidgren.Network.NetUtility.RelativeSequenceNumber(m_sequenceNumber, m_windowStart) //(Int32 nr, Int32 expected)
		Lidgren.Network.NetConnection m_connection = this.m_connection
		m_sequenceNumber = int32
		Lidgren.Network.NetMessageType m_receivedMessageType = message.m_receivedMessageType
		System.Int32 m_sequenceNumber2 = message.m_sequenceNumber
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>> m_queuedOutgoingAcks = m_connection.m_queuedOutgoingAcks
		ulong local10 = 0

		..ctor(m_receivedMessageType, m_sequenceNumber2) //(A item1, B item2)

		m_queuedOutgoingAcks.Enqueue(local10) //(T item)

		if (m_sequenceNumber != 0)
		    System.Int32 m_windowSize = this.m_windowSize
		    Lidgren.Network.NetBitVector m_earlyReceived = this.m_earlyReceived
		    System.Int32[] m_data = m_earlyReceived.m_data
		    local10 += local10
		    local10 -= local10
		    System.Int32 int322 = m_data[local10]
		    System.Int32 int323 = m_data[local10]
		    m_data[0] = int323
		    Lidgren.Network.NetIncomingMessage[] m_withheldMessages = this.m_withheldMessages
		    System.Int32 m_windowSize2 = this.m_windowSize

		    if (int323 == 0)
                goto INSN_1850C97AB
            endif
		    int323 = local18
		     += 4
		    message. = message
		    return
		      = m_windowSize2.
		    //UNKNOWN CLASS OFFSET READ HERE
		endif
        

		this.AdvanceWindow()
		Lidgren.Network.NetPeer m_peer = this.m_peer

		m_peer.ReleaseMessage(message) //(NetIncomingMessage msg)
		System.Int32 m_sequenceNumber3 = message.m_sequenceNumber
		m_sequenceNumber3 += 1

		if (m_peer >= 0)
            goto INSN_1850C96B7
        endif
		m_sequenceNumber3 += 1

		INSN_1850C96B7:
		Lidgren.Network.NetBitVector m_earlyReceived2 = this.m_earlyReceived
		System.Int32[] m_data2 = m_earlyReceived2.m_data
		int32 = m_sequenceNumber3
		message += message
		message -= message
		System.Int64 local26 = 1

		if ("{il2cpp array field local25->}" > local26)
		    Lidgren.Network.NetIncomingMessage[] m_withheldMessages2 = this.m_withheldMessages
		    Lidgren.Network.NetIncomingMessage netIncomingMessage = m_withheldMessages2[message]
		    message. = local10
		    Lidgren.Network.NetPeer m_peer2 = this.m_peer

		    m_peer2.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)

		    this.AdvanceWindow()
		    Lidgren.Network.NetBitVector m_earlyReceived3 = this.m_earlyReceived
		    m_sequenceNumber3 += 1
		    throw new System.NullReferenceException()

		    INSN_1850C97AB:


