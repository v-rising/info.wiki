Type: SendCustomInviteCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfo
	Epic.OnlineServices.ProductUserId[] get_TargetUserIds()
		Epic.OnlineServices.ProductUserId[] TargetUserIds = this.<TargetUserIds>k__BackingField
		return TargetUserIds



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfo
	System.Void set_TargetUserIds(Epic.OnlineServices.ProductUserId[] value)
		this.<TargetUserIds>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = other

		    T value4 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGetHandle<Epic.OnlineServices.ProductUserId>()
		    this.<TargetUserIds>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184BF5659
            endif
		endif
        

		this.Set()
		return

		INSN_184BF5659:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


