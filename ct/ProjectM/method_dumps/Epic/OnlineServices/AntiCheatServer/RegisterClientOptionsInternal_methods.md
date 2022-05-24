Type: RegisterClientOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.RegisterClientOptionsInternal
	System.Void set_ClientHandle(System.IntPtr value)
		this.m_ClientHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.RegisterClientOptionsInternal
	System.Void set_ClientType(Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientType value)
		this.m_ClientType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.RegisterClientOptionsInternal
	System.Void set_ClientPlatform(Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientPlatform value)
		this.m_ClientPlatform = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.RegisterClientOptionsInternal
	System.Void set_AccountId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.RegisterClientOptionsInternal
	System.Void set_IpAddress(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.RegisterClientOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatServer.RegisterClientOptions other)

		if (other != 0)
		    System.IntPtr ClientHandle = other.<ClientHandle>k__BackingField
		    this.m_ClientHandle = ClientHandle
		    Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientType ClientType = other.<ClientType>k__BackingField
		    this.m_ClientType = ClientType
		    Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientPlatform ClientPlatform = other.<ClientPlatform>k__BackingField
		    this.m_ClientPlatform = ClientPlatform

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.RegisterClientOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.RegisterClientOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


