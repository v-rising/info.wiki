Type: CredentialsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.CredentialsInternal
	System.String get_Id()
		System.IntPtr m_Id = this.m_Id

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.CredentialsInternal
	System.Void set_Id(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.CredentialsInternal
	System.String get_Token()
		System.IntPtr m_Token = this.m_Token

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.CredentialsInternal
	System.Void set_Token(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.CredentialsInternal
	Epic.OnlineServices.Auth.LoginCredentialType get_Type()
		Epic.OnlineServices.Auth.LoginCredentialType m_Type = this.m_Type
		return m_Type



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.CredentialsInternal
	System.Void set_Type(Epic.OnlineServices.Auth.LoginCredentialType value)
		this.m_Type = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.CredentialsInternal
	System.IntPtr get_SystemAuthCredentialsOptions()
		System.IntPtr m_SystemAuthCredentialsOptions = this.m_SystemAuthCredentialsOptions
		return m_SystemAuthCredentialsOptions



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.CredentialsInternal
	System.Void set_SystemAuthCredentialsOptions(System.IntPtr value)
		this.m_SystemAuthCredentialsOptions = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.CredentialsInternal
	Epic.OnlineServices.ExternalCredentialType get_ExternalType()
		Epic.OnlineServices.ExternalCredentialType m_ExternalType = this.m_ExternalType
		return m_ExternalType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.CredentialsInternal
	System.Void set_ExternalType(Epic.OnlineServices.ExternalCredentialType value)
		this.m_ExternalType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.CredentialsInternal
	System.Void Set(Epic.OnlineServices.Auth.Credentials other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Auth.LoginCredentialType Type = other.<Type>k__BackingField
		    this.m_Type = Type
		    System.IntPtr SystemAuthCredentialsOptions = other.<SystemAuthCredentialsOptions>k__BackingField
		    this.m_SystemAuthCredentialsOptions = SystemAuthCredentialsOptions
		    Epic.OnlineServices.ExternalCredentialType ExternalType = other.<ExternalType>k__BackingField
		    this.m_ExternalType = ExternalType
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.CredentialsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.CredentialsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


