Type: QueryUserInfoByExternalAccountCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		Epic.OnlineServices.EpicAccountId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	System.String get_ExternalAccountId()
		System.String ExternalAccountId = this.<ExternalAccountId>k__BackingField
		return ExternalAccountId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	System.Void set_ExternalAccountId(System.String value)
		this.<ExternalAccountId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	Epic.OnlineServices.ExternalAccountType get_AccountType()
		Epic.OnlineServices.ExternalAccountType AccountType = this.<AccountType>k__BackingField
		return AccountType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	System.Void set_AccountType(Epic.OnlineServices.ExternalAccountType value)
		this.<AccountType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	Epic.OnlineServices.EpicAccountId get_TargetUserId()
		Epic.OnlineServices.EpicAccountId TargetUserId = this.<TargetUserId>k__BackingField
		return TargetUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	System.Void set_TargetUserId(Epic.OnlineServices.EpicAccountId value)
		this.<TargetUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfoInternal> other)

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

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ExternalAccountId>k__BackingField = other

		    T value5 = .Value
		      = .

		    T value6 = .Value
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<TargetUserId>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1828F3953
            endif
		endif
        

		this.Set()
		return

		INSN_1828F3953:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


