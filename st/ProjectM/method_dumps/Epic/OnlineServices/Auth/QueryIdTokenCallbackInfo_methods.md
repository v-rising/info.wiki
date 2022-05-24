Type: QueryIdTokenCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfo
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		Epic.OnlineServices.EpicAccountId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfo
	Epic.OnlineServices.EpicAccountId get_TargetAccountId()
		Epic.OnlineServices.EpicAccountId TargetAccountId = this.<TargetAccountId>k__BackingField
		return TargetAccountId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfo
	System.Void set_TargetAccountId(Epic.OnlineServices.EpicAccountId value)
		this.<TargetAccountId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Auth.QueryIdTokenCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .

		    if (constant11 == 0)
		    endif
            

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local6

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<LocalUserId>k__BackingField = local11

		    T value4 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<TargetAccountId>k__BackingField = local15
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184AF3E6B
            endif
		endif
        

		this.Set()
		return

		INSN_184AF3E6B:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


