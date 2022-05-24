Type: ReceiveMessageFromPeerOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromPeerOptionsInternal
	System.Void set_PeerHandle(System.IntPtr value)
		this.m_PeerHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromPeerOptionsInternal
	System.Void set_Data(System.Byte[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Byte>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromPeerOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromPeerOptions other)

		if (other != 0)
		    System.IntPtr PeerHandle = other.<PeerHandle>k__BackingField
		    this.m_PeerHandle = PeerHandle
		    System.Byte[] Data = other.<Data>k__BackingField

		    this.Data = Data
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromPeerOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_PeerHandle = local2
		          = other.

		        this.set_Data()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromPeerOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


