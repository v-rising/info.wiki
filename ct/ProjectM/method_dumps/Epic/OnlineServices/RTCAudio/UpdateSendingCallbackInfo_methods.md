Type: UpdateSendingCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfo
	System.String get_RoomName()
		System.String RoomName = this.<RoomName>k__BackingField
		return RoomName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfo
	System.Void set_RoomName(System.String value)
		this.<RoomName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfo
	Epic.OnlineServices.RTCAudio.RTCAudioStatus get_AudioStatus()
		Epic.OnlineServices.RTCAudio.RTCAudioStatus AudioStatus = this.<AudioStatus>k__BackingField
		return AudioStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfo
	System.Void set_AudioStatus(Epic.OnlineServices.RTCAudio.RTCAudioStatus value)
		this.<AudioStatus>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfoInternal> other)

		if (constant1 == 0)
		endif
        

		if ( == 0)
            goto INSN_1826D32F4
        endif

		T value = this.Value

		T value2 = this.Value
		  = .

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		this.<ClientData>k__BackingField = other

		T value3 = .Value
		  = .

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		this.<LocalUserId>k__BackingField = other

		T value4 = .Value
		  = .

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<RoomName>k__BackingField = other

		T value5 = .Value
		this.<AudioStatus>k__BackingField = value5

		INSN_1826D32F4:
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1826D30A9
            endif
		endif
        

		this.Set()
		return

		INSN_1826D30A9:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


