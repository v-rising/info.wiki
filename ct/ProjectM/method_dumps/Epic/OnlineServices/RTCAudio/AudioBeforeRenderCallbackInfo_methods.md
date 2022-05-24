Type: AudioBeforeRenderCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfo
	System.String get_RoomName()
		System.String RoomName = this.<RoomName>k__BackingField
		return RoomName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfo
	System.Void set_RoomName(System.String value)
		this.<RoomName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfo
	Epic.OnlineServices.RTCAudio.AudioBuffer get_Buffer()
		Epic.OnlineServices.RTCAudio.AudioBuffer Buffer = this.<Buffer>k__BackingField
		return Buffer



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfo
	System.Void set_Buffer(Epic.OnlineServices.RTCAudio.AudioBuffer value)
		this.<Buffer>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfo
	Epic.OnlineServices.ProductUserId get_ParticipantId()
		Epic.OnlineServices.ProductUserId ParticipantId = this.<ParticipantId>k__BackingField
		return ParticipantId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfo
	System.Void set_ParticipantId(Epic.OnlineServices.ProductUserId value)
		this.<ParticipantId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfoInternal> other)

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

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.RTCAudio.AudioBufferInternal, Epic.OnlineServices.RTCAudio.AudioBuffer>()
		    this.<Buffer>k__BackingField = other

		    T value5 = .Value

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<ParticipantId>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1822D8D39
            endif
		endif
        

		this.Set()
		return

		INSN_1822D8D39:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


