Type: BeginSessionOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.BeginSessionOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.BeginSessionOptionsInternal
	System.Void set_Mode(Epic.OnlineServices.AntiCheatClient.AntiCheatClientMode value)
		this.m_Mode = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.BeginSessionOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatClient.BeginSessionOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.AntiCheatClient.AntiCheatClientMode Mode = other.<Mode>k__BackingField
		    this.m_Mode = Mode
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.BeginSessionOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.BeginSessionOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


