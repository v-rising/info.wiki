Type: ClientCredentials


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ClientCredentials
	System.String get_ClientId()
		System.String ClientId = this.<ClientId>k__BackingField
		return ClientId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ClientCredentials
	System.Void set_ClientId(System.String value)
		this.<ClientId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ClientCredentials
	System.String get_ClientSecret()
		System.String ClientSecret = this.<ClientSecret>k__BackingField
		return ClientSecret



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ClientCredentials
	System.Void set_ClientSecret(System.String value)
		this.<ClientSecret>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ClientCredentials
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Platform.ClientCredentialsInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientId>k__BackingField = local4

		    T value2 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientSecret>k__BackingField = local9
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ClientCredentials
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1823F0191
            endif
		endif
        

		T value = .Value
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientId>k__BackingField = ClientCredentialsInternal

		T value2 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientSecret>k__BackingField = ClientCredentialsInternal
		return

		INSN_1823F0191:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ClientCredentials
	System.Void .ctor()

		base..ctor()
		return


