Type: Token


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.String get_App()
		System.String App = this.<App>k__BackingField
		return App



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.Void set_App(System.String value)
		this.<App>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.String get_ClientId()
		System.String ClientId = this.<ClientId>k__BackingField
		return ClientId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.Void set_ClientId(System.String value)
		this.<ClientId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	Epic.OnlineServices.EpicAccountId get_AccountId()
		Epic.OnlineServices.EpicAccountId AccountId = this.<AccountId>k__BackingField
		return AccountId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.Void set_AccountId(Epic.OnlineServices.EpicAccountId value)
		this.<AccountId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.String get_AccessToken()
		System.String AccessToken = this.<AccessToken>k__BackingField
		return AccessToken



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.Void set_AccessToken(System.String value)
		this.<AccessToken>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.Double get_ExpiresIn()
		return 



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.Void set_ExpiresIn(System.Double value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.String get_ExpiresAt()
		System.String ExpiresAt = this.<ExpiresAt>k__BackingField
		return ExpiresAt



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.Void set_ExpiresAt(System.String value)
		this.<ExpiresAt>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	Epic.OnlineServices.Auth.AuthTokenType get_AuthType()
		Epic.OnlineServices.Auth.AuthTokenType AuthType = this.<AuthType>k__BackingField
		return AuthType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.Void set_AuthType(Epic.OnlineServices.Auth.AuthTokenType value)
		this.<AuthType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.String get_RefreshToken()
		System.String RefreshToken = this.<RefreshToken>k__BackingField
		return RefreshToken



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.Void set_RefreshToken(System.String value)
		this.<RefreshToken>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.Double get_RefreshExpiresIn()
		return 



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.Void set_RefreshExpiresIn(System.Double value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.String get_RefreshExpiresAt()
		System.String RefreshExpiresAt = this.<RefreshExpiresAt>k__BackingField
		return RefreshExpiresAt



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.Void set_RefreshExpiresAt(System.String value)
		this.<RefreshExpiresAt>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Auth.TokenInternal> other)

		if ( != 0)

		    T value = .Value
		      = .
		      = .
		      = .
		      = .
		    ulong local3 = 0

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<App>k__BackingField = other

		    T value2 = .Value
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientId>k__BackingField = other

		    T value3 = .Value
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<AccountId>k__BackingField = other

		    T value4 = .Value
		      = .
		      = .
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<AccessToken>k__BackingField = other

		    T value5 = .Value

		    T value6 = .Value
		      = .
		      = .

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ExpiresAt>k__BackingField = other

		    T value7 = .Value
		      = .

		    T value8 = .Value
		      = .

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<RefreshToken>k__BackingField = other

		    T value9 = .Value

		    T value10 = .Value

		    System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<RefreshExpiresAt>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182C39D90
            endif
		endif
        

		this.Set()
		return

		INSN_182C39D90:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.Token
	System.Void .ctor()

		base..ctor()
		return


