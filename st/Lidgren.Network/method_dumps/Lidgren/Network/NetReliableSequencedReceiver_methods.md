Type: NetReliableSequencedReceiver


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableSequencedReceiver
	System.Void .ctor(Lidgren.Network.NetConnection connection, System.Int32 windowSize)

		base..ctor(connection) //(NetConnection connection)
		this.m_windowSize = windowSize
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableSequencedReceiver
	System.Void AdvanceWindow()
		System.Int32 m_windowStart = this.m_windowStart
		m_windowStart += 1
		m_windowStart += 1
		this.m_windowStart = m_windowStart
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReliableSequencedReceiver
	System.Void ReceiveMessage(Lidgren.Network.NetIncomingMessage message)
		System.Int32 m_sequenceNumber = message.m_sequenceNumber
		System.Int32 m_windowStart = this.m_windowStart
		m_sequenceNumber -= m_windowStart
		m_sequenceNumber += 1536
		m_sequenceNumber += 1
		Lidgren.Network.NetConnection m_connection = this.m_connection
		Lidgren.Network.NetMessageType m_receivedMessageType = message.m_receivedMessageType

		m_connection.QueueAck(m_receivedMessageType, m_sequenceNumber) //(NetMessageType tp, Int32 sequenceNumber)

		if (m_sequenceNumber != 0)
		    System.Int32 m_windowStart2 = this.m_windowStart
		    m_windowStart2 += m_sequenceNumber
		    Lidgren.Network.NetConnection m_connection2 = this.m_connection
		    Lidgren.Network.NetConnectionStatistics m_statistics = m_connection2.m_statistics

		    m_statistics.MessageDropped()
		    return
		endif
        
		System.Int32 m_windowStart3 = this.m_windowStart
		m_windowStart3 += 1

		if (m_statistics >= 0)
            goto INSN_184580925
        endif
		m_windowStart3 += 1

		INSN_184580925:
		Lidgren.Network.NetPeer m_peer = this.m_peer
		this.m_windowStart = m_windowStart3

		m_peer.ReleaseMessage(message) //(NetIncomingMessage msg)
		throw new System.NullReferenceException()


