Type: LoginStatusChangedCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfo
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		Epic.OnlineServices.EpicAccountId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfo
	Epic.OnlineServices.LoginStatus get_PrevStatus()
		Epic.OnlineServices.LoginStatus PrevStatus = this.<PrevStatus>k__BackingField
		return PrevStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfo
	System.Void set_PrevStatus(Epic.OnlineServices.LoginStatus value)
		this.<PrevStatus>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfo
	Epic.OnlineServices.LoginStatus get_CurrentStatus()
		Epic.OnlineServices.LoginStatus CurrentStatus = this.<CurrentStatus>k__BackingField
		return CurrentStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfo
	System.Void set_CurrentStatus(Epic.OnlineServices.LoginStatus value)
		this.<CurrentStatus>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local4

		    T value2 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<LocalUserId>k__BackingField = local9

		    T value3 = .Value
		    this.<PrevStatus>k__BackingField = 0

		    T value4 = .Value
		    this.<CurrentStatus>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182EFB5E8
            endif
		endif
        

		T value = .Value
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = LoginStatusChangedCallbackInfoInternal

		T value2 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		this.<LocalUserId>k__BackingField = LoginStatusChangedCallbackInfoInternal

		T value3 = .Value
		this.<PrevStatus>k__BackingField = value3

		T value4 = .Value
		this.<CurrentStatus>k__BackingField = value4
		return

		INSN_182EFB5E8:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


