Type: QueryAgeGateCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfo
	System.String get_CountryCode()
		System.String CountryCode = this.<CountryCode>k__BackingField
		return CountryCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfo
	System.Void set_CountryCode(System.String value)
		this.<CountryCode>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfo
	System.UInt32 get_AgeOfConsent()
		System.UInt32 AgeOfConsent = this.<AgeOfConsent>k__BackingField
		return AgeOfConsent



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfo
	System.Void set_AgeOfConsent(System.UInt32 value)
		this.<AgeOfConsent>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.KWS.QueryAgeGateCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local6

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<CountryCode>k__BackingField = local11

		    T value4 = .Value
		      = .
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184AF0131
            endif
		endif
        

		T value = .Value

		T value2 = .Value
		  = .
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = QueryAgeGateCallbackInfoInternal

		T value3 = .Value
		  = .

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<CountryCode>k__BackingField = QueryAgeGateCallbackInfoInternal

		T value4 = .Value
		  = .
		return

		INSN_184AF0131:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


