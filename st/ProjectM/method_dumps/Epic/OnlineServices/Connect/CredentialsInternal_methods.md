Type: CredentialsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.CredentialsInternal
	System.String get_Token()
		System.IntPtr m_Token = this.m_Token

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.CredentialsInternal
	System.Void set_Token(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.CredentialsInternal
	Epic.OnlineServices.ExternalCredentialType get_Type()
		Epic.OnlineServices.ExternalCredentialType m_Type = this.m_Type
		return m_Type



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.CredentialsInternal
	System.Void set_Type(Epic.OnlineServices.ExternalCredentialType value)
		this.m_Type = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.CredentialsInternal
	System.Void Set(Epic.OnlineServices.Connect.Credentials other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.ExternalCredentialType Type = other.<Type>k__BackingField
		    this.m_Type = Type
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.CredentialsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.CredentialsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


