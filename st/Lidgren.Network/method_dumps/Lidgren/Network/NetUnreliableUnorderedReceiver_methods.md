Type: NetUnreliableUnorderedReceiver


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUnreliableUnorderedReceiver
	System.Void .ctor(Lidgren.Network.NetConnection connection)

		base..ctor(connection) //(NetConnection connection)
		Lidgren.Network.NetPeer m_peer = connection.m_peer
		Lidgren.Network.NetPeerConfiguration m_configuration = m_peer.m_configuration
		System.Boolean local5 = m_configuration.m_suppressUnreliableUnorderedAcks == False
		this.m_doFlowControl = local5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUnreliableUnorderedReceiver
	System.Void ReceiveMessage(Lidgren.Network.NetIncomingMessage msg)

		if (this.m_doFlowControl != False)
		    Lidgren.Network.NetConnection m_connection = this.m_connection
		    System.Int32 m_sequenceNumber = msg.m_sequenceNumber
		    Lidgren.Network.NetMessageType m_receivedMessageType = msg.m_receivedMessageType

		    m_connection.QueueAck(m_receivedMessageType, m_sequenceNumber) //(NetMessageType tp, Int32 sequenceNumber)
		endif
        
		Lidgren.Network.NetPeer m_peer = this.m_peer

		m_peer.ReleaseMessage(msg) //(NetIncomingMessage msg)
		return
		throw new System.NullReferenceException()


