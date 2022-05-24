Type: EnumerateModsCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.EnumerateModsCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.EnumerateModsCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.EnumerateModsCallbackInfo
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		Epic.OnlineServices.EpicAccountId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.EnumerateModsCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.EnumerateModsCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.EnumerateModsCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.EnumerateModsCallbackInfo
	Epic.OnlineServices.Mods.ModEnumerationType get_Type()
		Epic.OnlineServices.Mods.ModEnumerationType Type = this.<Type>k__BackingField
		return Type



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.EnumerateModsCallbackInfo
	System.Void set_Type(Epic.OnlineServices.Mods.ModEnumerationType value)
		this.<Type>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.EnumerateModsCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.EnumerateModsCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Mods.EnumerateModsCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<LocalUserId>k__BackingField = local6

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local10

		    T value4 = .Value
		      = .
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.EnumerateModsCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182503B81
            endif
		endif
        

		T value = .Value

		T value2 = .Value
		  = .
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		this.<LocalUserId>k__BackingField = EnumerateModsCallbackInfoInternal

		T value3 = .Value
		  = .

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = EnumerateModsCallbackInfoInternal

		T value4 = .Value
		  = .
		return

		INSN_182503B81:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.EnumerateModsCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


