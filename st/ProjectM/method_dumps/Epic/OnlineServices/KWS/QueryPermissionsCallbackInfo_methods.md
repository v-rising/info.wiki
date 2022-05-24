Type: QueryPermissionsCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	System.String get_KWSUserId()
		System.String KWSUserId = this.<KWSUserId>k__BackingField
		return KWSUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	System.Void set_KWSUserId(System.String value)
		this.<KWSUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	System.String get_DateOfBirth()
		System.String DateOfBirth = this.<DateOfBirth>k__BackingField
		return DateOfBirth



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	System.Void set_DateOfBirth(System.String value)
		this.<DateOfBirth>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	System.Boolean get_IsMinor()
		System.Boolean IsMinor = this.<IsMinor>k__BackingField
		return IsMinor



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	System.Void set_IsMinor(System.Boolean value)
		this.<IsMinor>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.KWS.QueryPermissionsCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .
		      = .
		    ulong local4 = 0

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value3 = .Value
		      = .
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = other

		    T value4 = .Value
		      = .
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<KWSUserId>k__BackingField = other

		    T value5 = .Value
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<DateOfBirth>k__BackingField = other

		    T value6 = .Value
		      = .

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<IsMinor>k__BackingField = boolean5
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184AF8213
            endif
		endif
        

		this.Set()
		return

		INSN_184AF8213:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


