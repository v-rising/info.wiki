Type: NetUnreliableSequencedReceiver


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUnreliableSequencedReceiver
	System.Void .ctor(Lidgren.Network.NetConnection connection)
		this.m_lastReceivedSequenceNumber = 4294967295

		base..ctor(connection) //(NetConnection connection)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUnreliableSequencedReceiver
	System.Void ReceiveMessage(Lidgren.Network.NetIncomingMessage msg)
		Lidgren.Network.NetConnection m_connection = this.m_connection
		System.Int32 m_sequenceNumber = msg.m_sequenceNumber
		Lidgren.Network.NetMessageType m_receivedMessageType = msg.m_receivedMessageType

		m_connection.QueueAck(m_receivedMessageType, m_sequenceNumber) //(NetMessageType tp, Int32 sequenceNumber)
		System.Int32 m_lastReceivedSequenceNumber = this.m_lastReceivedSequenceNumber
		m_sequenceNumber -= m_lastReceivedSequenceNumber
		m_sequenceNumber += 1535
		m_sequenceNumber += 1
		Lidgren.Network.NetPeer m_peer = this.m_peer
		this.m_lastReceivedSequenceNumber = m_sequenceNumber

		m_peer.ReleaseMessage(msg) //(NetIncomingMessage msg)
		return
		  = m_sequenceNumber.

		m_peer.MessageDropped()
		return
		throw new System.NullReferenceException()


