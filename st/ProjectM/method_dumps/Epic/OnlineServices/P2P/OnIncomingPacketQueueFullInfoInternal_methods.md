Type: OnIncomingPacketQueueFullInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfoInternal
	System.UInt64 get_PacketQueueMaxSizeBytes()
		System.UInt64 m_PacketQueueMaxSizeBytes = this.m_PacketQueueMaxSizeBytes
		return m_PacketQueueMaxSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfoInternal
	System.UInt64 get_PacketQueueCurrentSizeBytes()
		System.UInt64 m_PacketQueueCurrentSizeBytes = this.m_PacketQueueCurrentSizeBytes
		return m_PacketQueueCurrentSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfoInternal
	Epic.OnlineServices.ProductUserId get_OverflowPacketLocalUserId()
		System.IntPtr m_OverflowPacketLocalUserId = this.m_OverflowPacketLocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfoInternal
	System.Byte get_OverflowPacketChannel()
		System.Byte m_OverflowPacketChannel = this.m_OverflowPacketChannel
		return m_OverflowPacketChannel



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfoInternal
	System.UInt32 get_OverflowPacketSizeBytes()
		System.UInt32 m_OverflowPacketSizeBytes = this.m_OverflowPacketSizeBytes
		return m_OverflowPacketSizeBytes


