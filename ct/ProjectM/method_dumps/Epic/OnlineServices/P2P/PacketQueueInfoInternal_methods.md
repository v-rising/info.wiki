Type: PacketQueueInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
	System.UInt64 get_IncomingPacketQueueMaxSizeBytes()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
	System.Void set_IncomingPacketQueueMaxSizeBytes(System.UInt64 value)
		this.m_IncomingPacketQueueMaxSizeBytes = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
	System.UInt64 get_IncomingPacketQueueCurrentSizeBytes()
		System.UInt64 m_IncomingPacketQueueCurrentSizeBytes = this.m_IncomingPacketQueueCurrentSizeBytes
		return m_IncomingPacketQueueCurrentSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
	System.Void set_IncomingPacketQueueCurrentSizeBytes(System.UInt64 value)
		this.m_IncomingPacketQueueCurrentSizeBytes = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
	System.UInt64 get_IncomingPacketQueueCurrentPacketCount()
		System.UInt64 m_IncomingPacketQueueCurrentPacketCount = this.m_IncomingPacketQueueCurrentPacketCount
		return m_IncomingPacketQueueCurrentPacketCount



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
	System.Void set_IncomingPacketQueueCurrentPacketCount(System.UInt64 value)
		this.m_IncomingPacketQueueCurrentPacketCount = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
	System.UInt64 get_OutgoingPacketQueueMaxSizeBytes()
		System.UInt64 m_OutgoingPacketQueueMaxSizeBytes = this.m_OutgoingPacketQueueMaxSizeBytes
		return m_OutgoingPacketQueueMaxSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
	System.Void set_OutgoingPacketQueueMaxSizeBytes(System.UInt64 value)
		this.m_OutgoingPacketQueueMaxSizeBytes = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
	System.UInt64 get_OutgoingPacketQueueCurrentSizeBytes()
		System.UInt64 m_OutgoingPacketQueueCurrentSizeBytes = this.m_OutgoingPacketQueueCurrentSizeBytes
		return m_OutgoingPacketQueueCurrentSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
	System.Void set_OutgoingPacketQueueCurrentSizeBytes(System.UInt64 value)
		this.m_OutgoingPacketQueueCurrentSizeBytes = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
	System.UInt64 get_OutgoingPacketQueueCurrentPacketCount()
		System.UInt64 m_OutgoingPacketQueueCurrentPacketCount = this.m_OutgoingPacketQueueCurrentPacketCount
		return m_OutgoingPacketQueueCurrentPacketCount



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
	System.Void set_OutgoingPacketQueueCurrentPacketCount(System.UInt64 value)
		this.m_OutgoingPacketQueueCurrentPacketCount = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
	System.Void Set(Epic.OnlineServices.P2P.PacketQueueInfo other)

		if (other != 0)
		    System.UInt64 IncomingPacketQueueMaxSizeBytes = other.<IncomingPacketQueueMaxSizeBytes>k__BackingField
		    this.m_IncomingPacketQueueMaxSizeBytes = IncomingPacketQueueMaxSizeBytes
		    System.UInt64 IncomingPacketQueueCurrentSizeBytes = other.<IncomingPacketQueueCurrentSizeBytes>k__BackingField
		    this.m_IncomingPacketQueueCurrentSizeBytes = IncomingPacketQueueCurrentSizeBytes
		    System.UInt64 IncomingPacketQueueCurrentPacketCount = other.<IncomingPacketQueueCurrentPacketCount>k__BackingField
		    this.m_IncomingPacketQueueCurrentPacketCount = IncomingPacketQueueCurrentPacketCount
		    System.UInt64 OutgoingPacketQueueMaxSizeBytes = other.<OutgoingPacketQueueMaxSizeBytes>k__BackingField
		    this.m_OutgoingPacketQueueMaxSizeBytes = OutgoingPacketQueueMaxSizeBytes
		    System.UInt64 OutgoingPacketQueueCurrentSizeBytes = other.<OutgoingPacketQueueCurrentSizeBytes>k__BackingField
		    this.m_OutgoingPacketQueueCurrentSizeBytes = OutgoingPacketQueueCurrentSizeBytes
		    System.UInt64 OutgoingPacketQueueCurrentPacketCount = other.<OutgoingPacketQueueCurrentPacketCount>k__BackingField
		    this.m_OutgoingPacketQueueCurrentPacketCount = OutgoingPacketQueueCurrentPacketCount
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_IncomingPacketQueueMaxSizeBytes = local2
		          = other.
		        this.m_IncomingPacketQueueCurrentSizeBytes = local2
		          = other.
		        this.m_IncomingPacketQueueCurrentPacketCount = local2
		          = other.
		        this.m_OutgoingPacketQueueMaxSizeBytes = local2
		          = other.
		        this.m_OutgoingPacketQueueCurrentSizeBytes = local2
		          = other.
		        this.m_OutgoingPacketQueueCurrentPacketCount = local2
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
	System.Void Dispose()


