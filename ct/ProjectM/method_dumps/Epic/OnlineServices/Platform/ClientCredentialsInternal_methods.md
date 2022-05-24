Type: ClientCredentialsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ClientCredentialsInternal
	System.String get_ClientId()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ClientCredentialsInternal
	System.Void set_ClientId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ClientCredentialsInternal
	System.String get_ClientSecret()
		System.IntPtr m_ClientSecret = this.m_ClientSecret

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ClientCredentialsInternal
	System.Void set_ClientSecret(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ClientCredentialsInternal
	System.Void Set(Epic.OnlineServices.Platform.ClientCredentials other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ClientCredentialsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ClientCredentialsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


