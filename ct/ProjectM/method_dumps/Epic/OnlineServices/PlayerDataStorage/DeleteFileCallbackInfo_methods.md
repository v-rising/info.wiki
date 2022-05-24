Type: DeleteFileCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.DeleteFileCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.DeleteFileCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.DeleteFileCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.DeleteFileCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.DeleteFileCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.DeleteFileCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.DeleteFileCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.DeleteFileCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.PlayerDataStorage.DeleteFileCallbackInfoInternal> other)

		if (constant1 == 0)
		endif
        

		if ( == 0)
            goto INSN_182427520
        endif

		T value = .Value

		T value2 = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = local5

		T value3 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		this.<LocalUserId>k__BackingField = local9

		INSN_182427520:
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.DeleteFileCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18242738E
            endif
		endif
        

		if (constant12 != 0)
            goto INSN_182427246
        endif

		INSN_182427246:

		T value = .Value

		T value2 = .Value
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = DeleteFileCallbackInfoInternal

		T value3 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		this.<LocalUserId>k__BackingField = DeleteFileCallbackInfoInternal
		return

		INSN_18242738E:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.DeleteFileCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


