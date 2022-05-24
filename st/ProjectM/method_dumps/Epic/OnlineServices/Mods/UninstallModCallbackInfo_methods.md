Type: UninstallModCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.UninstallModCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.UninstallModCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.UninstallModCallbackInfo
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		Epic.OnlineServices.EpicAccountId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.UninstallModCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.UninstallModCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.UninstallModCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.UninstallModCallbackInfo
	Epic.OnlineServices.Mods.ModIdentifier get_Mod()
		Epic.OnlineServices.Mods.ModIdentifier Mod = this.<Mod>k__BackingField
		return Mod



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.UninstallModCallbackInfo
	System.Void set_Mod(Epic.OnlineServices.Mods.ModIdentifier value)
		this.<Mod>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.UninstallModCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.UninstallModCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Mods.UninstallModCallbackInfoInternal> other)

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

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Mods.ModIdentifierInternal, Epic.OnlineServices.Mods.ModIdentifier>()
		    this.<Mod>k__BackingField = local15
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.UninstallModCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184787E3B
            endif
		endif
        

		this.Set()
		return

		INSN_184787E3B:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.UninstallModCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


