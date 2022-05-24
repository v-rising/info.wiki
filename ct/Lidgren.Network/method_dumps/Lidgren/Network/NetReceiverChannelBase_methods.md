Type: NetReceiverChannelBase


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetReceiverChannelBase
	System.Void .ctor(Lidgren.Network.NetConnection connection)

		base..ctor()
		this.m_connection = connection
		Lidgren.Network.NetPeer m_peer = connection.m_peer
		this.m_peer = m_peer
		throw new System.NullReferenceException()


