Type: LoginCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		Epic.OnlineServices.EpicAccountId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	Epic.OnlineServices.Auth.PinGrantInfo get_PinGrantInfo()
		Epic.OnlineServices.Auth.PinGrantInfo PinGrantInfo = this.<PinGrantInfo>k__BackingField
		return PinGrantInfo



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	System.Void set_PinGrantInfo(Epic.OnlineServices.Auth.PinGrantInfo value)
		this.<PinGrantInfo>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	Epic.OnlineServices.ContinuanceToken get_ContinuanceToken()
		Epic.OnlineServices.ContinuanceToken ContinuanceToken = this.<ContinuanceToken>k__BackingField
		return ContinuanceToken



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	System.Void set_ContinuanceToken(Epic.OnlineServices.ContinuanceToken value)
		this.<ContinuanceToken>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo get_AccountFeatureRestrictedInfo()
		Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo AccountFeatureRestrictedInfo = this.<AccountFeatureRestrictedInfo>k__BackingField
		return AccountFeatureRestrictedInfo



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	System.Void set_AccountFeatureRestrictedInfo(Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo value)
		this.<AccountFeatureRestrictedInfo>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	Epic.OnlineServices.EpicAccountId get_SelectedAccountId()
		Epic.OnlineServices.EpicAccountId SelectedAccountId = this.<SelectedAccountId>k__BackingField
		return SelectedAccountId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	System.Void set_SelectedAccountId(Epic.OnlineServices.EpicAccountId value)
		this.<SelectedAccountId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Auth.LoginCallbackInfoInternal> other)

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

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<LocalUserId>k__BackingField = other

		    T value4 = .Value
		      = .
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Auth.PinGrantInfoInternal, Epic.OnlineServices.Auth.PinGrantInfo>()
		    this.<PinGrantInfo>k__BackingField = other

		    T value5 = .Value
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ContinuanceToken>()
		    this.<ContinuanceToken>k__BackingField = other

		    T value6 = .Value
		      = .

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Auth.AccountFeatureRestrictedInfoInternal, Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo>()
		    this.<AccountFeatureRestrictedInfo>k__BackingField = other

		    T value7 = .Value

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<SelectedAccountId>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184C25241
            endif
		endif
        

		this.Set()
		return

		INSN_184C25241:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


