Type: ParticipantUpdatedCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	System.String get_RoomName()
		System.String RoomName = this.<RoomName>k__BackingField
		return RoomName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	System.Void set_RoomName(System.String value)
		this.<RoomName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	Epic.OnlineServices.ProductUserId get_ParticipantId()
		Epic.OnlineServices.ProductUserId ParticipantId = this.<ParticipantId>k__BackingField
		return ParticipantId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	System.Void set_ParticipantId(Epic.OnlineServices.ProductUserId value)
		this.<ParticipantId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	System.Boolean get_Speaking()
		System.Boolean Speaking = this.<Speaking>k__BackingField
		return Speaking



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	System.Void set_Speaking(System.Boolean value)
		this.<Speaking>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	Epic.OnlineServices.RTCAudio.RTCAudioStatus get_AudioStatus()
		Epic.OnlineServices.RTCAudio.RTCAudioStatus AudioStatus = this.<AudioStatus>k__BackingField
		return AudioStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	System.Void set_AudioStatus(Epic.OnlineServices.RTCAudio.RTCAudioStatus value)
		this.<AudioStatus>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .
		    ulong local3 = 0

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = other

		    T value3 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<RoomName>k__BackingField = other

		    T value4 = .Value
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<ParticipantId>k__BackingField = other

		    T value5 = .Value

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Speaking>k__BackingField = boolean5

		    T value6 = .Value
		    this.<AudioStatus>k__BackingField = value6
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184B64399
            endif
		endif
        

		this.Set()
		return

		INSN_184B64399:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


