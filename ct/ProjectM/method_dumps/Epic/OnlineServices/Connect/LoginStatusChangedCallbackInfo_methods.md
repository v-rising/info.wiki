Type: LoginStatusChangedCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfo
	Epic.OnlineServices.LoginStatus get_PreviousStatus()
		Epic.OnlineServices.LoginStatus PreviousStatus = this.<PreviousStatus>k__BackingField
		return PreviousStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfo
	System.Void set_PreviousStatus(Epic.OnlineServices.LoginStatus value)
		this.<PreviousStatus>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfo
	Epic.OnlineServices.LoginStatus get_CurrentStatus()
		Epic.OnlineServices.LoginStatus CurrentStatus = this.<CurrentStatus>k__BackingField
		return CurrentStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfo
	System.Void set_CurrentStatus(Epic.OnlineServices.LoginStatus value)
		this.<CurrentStatus>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local4

		    T value2 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = local9

		    T value3 = .Value
		    this.<PreviousStatus>k__BackingField = 0

		    T value4 = .Value
		    this.<CurrentStatus>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182EFB388
            endif
		endif
        

		T value = .Value
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = LoginStatusChangedCallbackInfoInternal

		T value2 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		this.<LocalUserId>k__BackingField = LoginStatusChangedCallbackInfoInternal

		T value3 = .Value
		this.<PreviousStatus>k__BackingField = value3

		T value4 = .Value
		this.<CurrentStatus>k__BackingField = value4
		return

		INSN_182EFB388:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


