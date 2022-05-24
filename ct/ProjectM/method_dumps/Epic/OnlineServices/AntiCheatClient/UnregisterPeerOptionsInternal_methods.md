Type: UnregisterPeerOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.UnregisterPeerOptionsInternal
	System.Void set_PeerHandle(System.IntPtr value)
		this.m_PeerHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.UnregisterPeerOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatClient.UnregisterPeerOptions other)

		if (other != 0)
		    System.IntPtr PeerHandle = other.<PeerHandle>k__BackingField
		    this.m_PeerHandle = PeerHandle
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.UnregisterPeerOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_PeerHandle = other
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.UnregisterPeerOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


