Type: TokenInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.String get_App()
		System.IntPtr m_App = this.m_App

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.Void set_App(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.String get_ClientId()
		System.IntPtr m_ClientId = this.m_ClientId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.Void set_ClientId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	Epic.OnlineServices.EpicAccountId get_AccountId()
		System.IntPtr m_AccountId = this.m_AccountId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.Void set_AccountId(Epic.OnlineServices.EpicAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.String get_AccessToken()
		System.IntPtr m_AccessToken = this.m_AccessToken

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.Void set_AccessToken(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.Double get_ExpiresIn()
		return 



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.Void set_ExpiresIn(System.Double value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.String get_ExpiresAt()
		System.IntPtr m_ExpiresAt = this.m_ExpiresAt

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.Void set_ExpiresAt(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	Epic.OnlineServices.Auth.AuthTokenType get_AuthType()
		Epic.OnlineServices.Auth.AuthTokenType m_AuthType = this.m_AuthType
		return m_AuthType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.Void set_AuthType(Epic.OnlineServices.Auth.AuthTokenType value)
		this.m_AuthType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.String get_RefreshToken()
		System.IntPtr m_RefreshToken = this.m_RefreshToken

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.Void set_RefreshToken(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.Double get_RefreshExpiresIn()
		return 



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.Void set_RefreshExpiresIn(System.Double value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.String get_RefreshExpiresAt()
		System.IntPtr m_RefreshExpiresAt = this.m_RefreshExpiresAt

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.Void set_RefreshExpiresAt(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.Void Set(Epic.OnlineServices.Auth.Token other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Double ExpiresIn = other.<ExpiresIn>k__BackingField
		    this.m_ExpiresIn = ExpiresIn

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Auth.AuthTokenType AuthType = other.<AuthType>k__BackingField
		    this.m_AuthType = AuthType

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Double RefreshExpiresIn = other.<RefreshExpiresIn>k__BackingField
		    this.m_RefreshExpiresIn = RefreshExpiresIn

		    System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.TokenInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


