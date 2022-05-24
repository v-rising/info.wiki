Type: WriteFileCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfo
	System.String get_Filename()
		System.String Filename = this.<Filename>k__BackingField
		return Filename



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfo
	System.Void set_Filename(System.String value)
		this.<Filename>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local6

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = local11

		    T value4 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Filename>k__BackingField = local15
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184A7434B
            endif
		endif
        

		this.Set()
		return

		INSN_184A7434B:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


