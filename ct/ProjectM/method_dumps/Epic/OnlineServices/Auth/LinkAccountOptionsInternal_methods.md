Type: LinkAccountOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LinkAccountOptionsInternal
	System.Void set_LinkAccountFlags(Epic.OnlineServices.Auth.LinkAccountFlags value)
		this.m_LinkAccountFlags = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LinkAccountOptionsInternal
	System.Void set_ContinuanceToken(Epic.OnlineServices.ContinuanceToken value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LinkAccountOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LinkAccountOptionsInternal
	System.Void Set(Epic.OnlineServices.Auth.LinkAccountOptions other)

		if (other != 0)
		    Epic.OnlineServices.Auth.LinkAccountFlags LinkAccountFlags = other.<LinkAccountFlags>k__BackingField
		    this.m_LinkAccountFlags = LinkAccountFlags

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LinkAccountOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LinkAccountOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


