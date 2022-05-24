Type: NetSenderChannelBase


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetSenderChannelBase
	System.Int32 get_QueuedSendsCount()
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> m_queuedSends = this.m_queuedSends

		System.Int32 count = m_queuedSends.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetSenderChannelBase
	System.Boolean NeedToSendMessages()
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> m_queuedSends = this.m_queuedSends

		System.Int32 count = m_queuedSends.Count
		System.Boolean local3 = count > 0
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetSenderChannelBase
	System.Void .ctor()

		base..ctor()
		return


