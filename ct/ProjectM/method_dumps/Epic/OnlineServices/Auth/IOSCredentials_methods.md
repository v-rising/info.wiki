Type: IOSCredentials


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentials
	System.String get_Id()
		System.String Id = this.<Id>k__BackingField
		return Id



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentials
	System.Void set_Id(System.String value)
		this.<Id>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentials
	System.String get_Token()
		System.String Token = this.<Token>k__BackingField
		return Token



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentials
	System.Void set_Token(System.String value)
		this.<Token>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentials
	Epic.OnlineServices.Auth.LoginCredentialType get_Type()
		Epic.OnlineServices.Auth.LoginCredentialType Type = this.<Type>k__BackingField
		return Type



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentials
	System.Void set_Type(Epic.OnlineServices.Auth.LoginCredentialType value)
		this.<Type>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentials
	Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptions get_SystemAuthCredentialsOptions()
		Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptions SystemAuthCredentialsOptions = this.<SystemAuthCredentialsOptions>k__BackingField
		return SystemAuthCredentialsOptions



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentials
	System.Void set_SystemAuthCredentialsOptions(Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptions value)
		this.<SystemAuthCredentialsOptions>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentials
	Epic.OnlineServices.ExternalCredentialType get_ExternalType()
		Epic.OnlineServices.ExternalCredentialType ExternalType = this.<ExternalType>k__BackingField
		return ExternalType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentials
	System.Void set_ExternalType(Epic.OnlineServices.ExternalCredentialType value)
		this.<ExternalType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentials
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Auth.IOSCredentialsInternal> other)

		if ( != 0)

		    T value = .Value
		      = .
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Id>k__BackingField = other

		    T value2 = .Value
		      = .
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Token>k__BackingField = other

		    T value3 = .Value
		      = .

		    T value4 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptionsInternal, Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptions>()
		    this.<SystemAuthCredentialsOptions>k__BackingField = other

		    T value5 = .Value
		      = .
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentials
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18295C253
            endif
		endif
        

		this.Set()
		return

		INSN_18295C253:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentials
	System.Void .ctor()

		base..ctor()
		return


