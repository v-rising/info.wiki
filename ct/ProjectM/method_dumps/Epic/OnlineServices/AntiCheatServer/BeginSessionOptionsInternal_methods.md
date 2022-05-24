Type: BeginSessionOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.BeginSessionOptionsInternal
	System.Void set_RegisterTimeoutSeconds(System.UInt32 value)
		this.m_RegisterTimeoutSeconds = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.BeginSessionOptionsInternal
	System.Void set_ServerName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.BeginSessionOptionsInternal
	System.Void set_EnableGameplayData(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.BeginSessionOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.BeginSessionOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatServer.BeginSessionOptions other)

		if (other != 0)
		    System.UInt32 RegisterTimeoutSeconds = other.<RegisterTimeoutSeconds>k__BackingField
		    this.m_RegisterTimeoutSeconds = RegisterTimeoutSeconds

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.BeginSessionOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.BeginSessionOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


