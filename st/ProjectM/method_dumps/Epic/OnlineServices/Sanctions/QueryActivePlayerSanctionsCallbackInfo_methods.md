Type: QueryActivePlayerSanctionsCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfo
	Epic.OnlineServices.ProductUserId get_TargetUserId()
		Epic.OnlineServices.ProductUserId TargetUserId = this.<TargetUserId>k__BackingField
		return TargetUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfo
	System.Void set_TargetUserId(Epic.OnlineServices.ProductUserId value)
		this.<TargetUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local6

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<TargetUserId>k__BackingField = local11

		    T value4 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = local15
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184AEF8CB
            endif
		endif
        

		this.Set()
		return

		INSN_184AEF8CB:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


