Type: SetClientNetworkStateOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.SetClientNetworkStateOptionsInternal
	System.Void set_ClientHandle(System.IntPtr value)
		this.m_ClientHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.SetClientNetworkStateOptionsInternal
	System.Void set_IsNetworkActive(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.SetClientNetworkStateOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatServer.SetClientNetworkStateOptions other)

		if (other != 0)
		    System.IntPtr ClientHandle = other.<ClientHandle>k__BackingField
		    this.m_ClientHandle = ClientHandle

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.SetClientNetworkStateOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.SetClientNetworkStateOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


