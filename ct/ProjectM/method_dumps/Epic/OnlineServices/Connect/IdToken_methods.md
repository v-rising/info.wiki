Type: IdToken


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.IdToken
	Epic.OnlineServices.ProductUserId get_ProductUserId()
		Epic.OnlineServices.ProductUserId ProductUserId = this.<ProductUserId>k__BackingField
		return ProductUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.IdToken
	System.Void set_ProductUserId(Epic.OnlineServices.ProductUserId value)
		this.<ProductUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.IdToken
	System.String get_JsonWebToken()
		System.String JsonWebToken = this.<JsonWebToken>k__BackingField
		return JsonWebToken



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.IdToken
	System.Void set_JsonWebToken(System.String value)
		this.<JsonWebToken>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.IdToken
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Connect.IdTokenInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<ProductUserId>k__BackingField = local4

		    T value2 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<JsonWebToken>k__BackingField = local7
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.IdToken
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18295CFC2
            endif
		endif
        

		T value = .Value
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		this.<ProductUserId>k__BackingField = IdTokenInternal

		T value2 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<JsonWebToken>k__BackingField = IdTokenInternal
		return

		INSN_18295CFC2:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.IdToken
	System.Void .ctor()

		base..ctor()
		return


