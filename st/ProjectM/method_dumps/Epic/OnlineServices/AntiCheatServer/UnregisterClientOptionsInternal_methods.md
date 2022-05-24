Type: UnregisterClientOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.UnregisterClientOptionsInternal
	System.Void set_ClientHandle(System.IntPtr value)
		this.m_ClientHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.UnregisterClientOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatServer.UnregisterClientOptions other)

		if (other != 0)
		    System.IntPtr ClientHandle = other.<ClientHandle>k__BackingField
		    this.m_ClientHandle = ClientHandle
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.UnregisterClientOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_ClientHandle = other
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.UnregisterClientOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


