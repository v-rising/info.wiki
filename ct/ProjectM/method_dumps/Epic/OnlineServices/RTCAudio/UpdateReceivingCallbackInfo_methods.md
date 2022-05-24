Type: UpdateReceivingCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	System.String get_RoomName()
		System.String RoomName = this.<RoomName>k__BackingField
		return RoomName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	System.Void set_RoomName(System.String value)
		this.<RoomName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	Epic.OnlineServices.ProductUserId get_ParticipantId()
		Epic.OnlineServices.ProductUserId ParticipantId = this.<ParticipantId>k__BackingField
		return ParticipantId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	System.Void set_ParticipantId(Epic.OnlineServices.ProductUserId value)
		this.<ParticipantId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	System.Boolean get_AudioEnabled()
		System.Boolean AudioEnabled = this.<AudioEnabled>k__BackingField
		return AudioEnabled



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	System.Void set_AudioEnabled(System.Boolean value)
		this.<AudioEnabled>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfoInternal> other)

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

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = other

		    T value4 = .Value
		      = .
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<RoomName>k__BackingField = other

		    T value5 = .Value
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<ParticipantId>k__BackingField = other

		    T value6 = .Value
		      = .

		    if (constant49 == 0)
		    endif
            

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<AudioEnabled>k__BackingField = boolean5
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1826D26B3
            endif
		endif
        

		this.Set()
		return

		INSN_1826D26B3:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


