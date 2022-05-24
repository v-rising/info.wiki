Type: NetReliableUnorderedReceiver


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableUnorderedReceiver
	System.Void .ctor(Lidgren.Network.NetConnection connection, System.Int32 windowSize)

		base..ctor(connection) //(NetConnection connection)
		this.m_windowSize = windowSize
		Lidgren.Network.NetBitVector netBitVector = new Lidgren.Network.NetBitVector()

		netBitVector..ctor(windowSize) //(Int32 bitsCapacity)
		this.m_earlyReceived = netBitVector



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableUnorderedReceiver
	System.Void AdvanceWindow()
		Lidgren.Network.NetBitVector m_earlyReceived = this.m_earlyReceived

		m_earlyReceived.Set()
		System.Int32 m_windowStart = this.m_windowStart
		m_windowStart += 1

		if (m_earlyReceived < 0)
		    m_windowStart += 1
		endif
        
		this.m_windowStart = m_windowStart
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableUnorderedReceiver
	System.Void ReceiveMessage(Lidgren.Network.NetIncomingMessage message)
		System.Int32 m_sequenceNumber = message.m_sequenceNumber
		System.Int32 m_windowStart = this.m_windowStart
		m_sequenceNumber -= m_windowStart
		m_sequenceNumber += 1536
		m_sequenceNumber += 1
		Lidgren.Network.NetConnection m_connection = this.m_connection
		System.Int32 m_sequenceNumber2 = message.m_sequenceNumber
		Lidgren.Network.NetMessageType m_receivedMessageType = message.m_receivedMessageType

		m_connection.QueueAck(m_receivedMessageType, m_sequenceNumber2) //(NetMessageType tp, Int32 sequenceNumber)

		if (m_sequenceNumber != 0)
		    System.Int32 m_windowSize = this.m_windowSize
		    Lidgren.Network.NetBitVector m_earlyReceived = this.m_earlyReceived

		    System.Boolean bit = m_earlyReceived.Bit

		    if (bit == False)
		        Lidgren.Network.NetBitVector m_earlyReceived2 = this.m_earlyReceived
		        System.Int32 m_sequenceNumber3 = message.m_sequenceNumber

		        m_earlyReceived2.Set()
		        Lidgren.Network.NetPeer m_peer = this.m_peer

		        m_peer.ReleaseMessage(message) //(NetIncomingMessage msg)
		        return
		    endif
            
		    Lidgren.Network.NetConnection m_connection2 = this.m_connection
		    Lidgren.Network.NetConnectionStatistics m_statistics = m_connection2.m_statistics

		    m_statistics.MessageDropped()
		    return
		endif
        
		Lidgren.Network.NetBitVector m_earlyReceived3 = this.m_earlyReceived

		m_earlyReceived3.Set()
		System.Int32 m_windowStart2 = this.m_windowStart
		m_windowStart2 += 1

		if (m_earlyReceived3 >= 0)
            goto INSN_185E9B8E6
        endif
		m_windowStart2 += 1

		INSN_185E9B8E6:
		Lidgren.Network.NetPeer m_peer2 = this.m_peer
		this.m_windowStart = m_windowStart2

		m_peer2.ReleaseMessage(message) //(NetIncomingMessage msg)
		System.Int32 m_sequenceNumber4 = message.m_sequenceNumber
		m_sequenceNumber4 += 1

		if (m_peer2 >= 0)
            goto INSN_185E9B918
        endif
		m_sequenceNumber4 += 1

		INSN_185E9B918:
		Lidgren.Network.NetBitVector m_earlyReceived4 = this.m_earlyReceived
		m_windowStart2 = m_sequenceNumber4

		System.Boolean bit2 = m_earlyReceived4.Bit

		if (bit2 != False)
		    Lidgren.Network.NetBitVector m_earlyReceived5 = this.m_earlyReceived

		    m_earlyReceived5.Set()
		    System.Int32 m_windowStart3 = this.m_windowStart
		    m_windowStart3 += 1

		    if (m_earlyReceived5 >= 0)
                goto INSN_185E9B976
            endif
		    m_windowStart3 += 1

		    INSN_185E9B976:
		    this.m_windowStart = m_windowStart3
		    m_sequenceNumber4 += 1
		    Lidgren.Network.NetBitVector m_earlyReceived6 = this.m_earlyReceived

		    if (m_earlyReceived6 != 0)
                goto INSN_185E9B930
            endif
		    throw new System.NullReferenceException()


