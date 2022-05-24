Type: HideFriendsCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.HideFriendsCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.HideFriendsCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.HideFriendsCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.HideFriendsCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.HideFriendsCallbackInfo
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		Epic.OnlineServices.EpicAccountId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.HideFriendsCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.HideFriendsCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.HideFriendsCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.UI.HideFriendsCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value

		    System.Object clientData = .ClientData
		    this.<ClientData>k__BackingField = clientData

		    T value3 = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<LocalUserId>k__BackingField = local8
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.HideFriendsCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_181FA3F4F
            endif
		endif
        

		T value = .Value

		T value2 = .Value

		System.Object clientData = .ClientData
		this.<ClientData>k__BackingField = clientData

		T value3 = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		this.<LocalUserId>k__BackingField = clientData
		return

		INSN_181FA3F4F:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.HideFriendsCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


