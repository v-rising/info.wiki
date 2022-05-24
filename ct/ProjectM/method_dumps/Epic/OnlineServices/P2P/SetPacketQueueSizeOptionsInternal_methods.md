Type: SetPacketQueueSizeOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SetPacketQueueSizeOptionsInternal
	System.Void set_IncomingPacketQueueMaxSizeBytes(System.UInt64 value)
		this.m_IncomingPacketQueueMaxSizeBytes = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SetPacketQueueSizeOptionsInternal
	System.Void set_OutgoingPacketQueueMaxSizeBytes(System.UInt64 value)
		this.m_OutgoingPacketQueueMaxSizeBytes = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SetPacketQueueSizeOptionsInternal
	System.Void Set(Epic.OnlineServices.P2P.SetPacketQueueSizeOptions other)

		if (other != 0)
		    System.UInt64 IncomingPacketQueueMaxSizeBytes = other.<IncomingPacketQueueMaxSizeBytes>k__BackingField
		    this.m_IncomingPacketQueueMaxSizeBytes = IncomingPacketQueueMaxSizeBytes
		    System.UInt64 OutgoingPacketQueueMaxSizeBytes = other.<OutgoingPacketQueueMaxSizeBytes>k__BackingField
		    this.m_OutgoingPacketQueueMaxSizeBytes = OutgoingPacketQueueMaxSizeBytes
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SetPacketQueueSizeOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_IncomingPacketQueueMaxSizeBytes = local2
		          = other.
		        this.m_OutgoingPacketQueueMaxSizeBytes = local2
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SetPacketQueueSizeOptionsInternal
	System.Void Dispose()


