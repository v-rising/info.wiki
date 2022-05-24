Type: UserToken


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.UserToken
	Epic.OnlineServices.ProductUserId get_ProductUserId()
		Epic.OnlineServices.ProductUserId ProductUserId = this.<ProductUserId>k__BackingField
		return ProductUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.UserToken
	System.Void set_ProductUserId(Epic.OnlineServices.ProductUserId value)
		this.<ProductUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.UserToken
	System.String get_Token()
		System.String Token = this.<Token>k__BackingField
		return Token



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.UserToken
	System.Void set_Token(System.String value)
		this.<Token>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.UserToken
	System.Void Set(System.Nullable`1<Epic.OnlineServices.RTCAdmin.UserTokenInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<ProductUserId>k__BackingField = local4

		    T value2 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Token>k__BackingField = local7
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.UserToken
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1826DC452
            endif
		endif
        

		T value = .Value
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		this.<ProductUserId>k__BackingField = UserTokenInternal

		T value2 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Token>k__BackingField = UserTokenInternal
		return

		INSN_1826DC452:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.UserToken
	System.Void .ctor()

		base..ctor()
		return


