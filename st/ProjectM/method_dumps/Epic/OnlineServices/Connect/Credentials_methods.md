Type: Credentials


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.Credentials
	System.String get_Token()
		System.String Token = this.<Token>k__BackingField
		return Token



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.Credentials
	System.Void set_Token(System.String value)
		this.<Token>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.Credentials
	Epic.OnlineServices.ExternalCredentialType get_Type()
		Epic.OnlineServices.ExternalCredentialType Type = this.<Type>k__BackingField
		return Type



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.Credentials
	System.Void set_Type(Epic.OnlineServices.ExternalCredentialType value)
		this.<Type>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.Credentials
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Connect.CredentialsInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Token>k__BackingField = local4

		    T value2 = .Value
		    this.<Type>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.Credentials
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184B79170
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Token>k__BackingField = CredentialsInternal

		T value2 = .Value
		this.<Type>k__BackingField = value2
		return

		INSN_184B79170:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.Credentials
	System.Void .ctor()

		base..ctor()
		return


