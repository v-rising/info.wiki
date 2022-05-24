Type: AudioOutputStateCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputStateCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputStateCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputStateCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputStateCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputStateCallbackInfo
	System.String get_RoomName()
		System.String RoomName = this.<RoomName>k__BackingField
		return RoomName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputStateCallbackInfo
	System.Void set_RoomName(System.String value)
		this.<RoomName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputStateCallbackInfo
	Epic.OnlineServices.RTCAudio.RTCAudioOutputStatus get_Status()
		Epic.OnlineServices.RTCAudio.RTCAudioOutputStatus Status = this.<Status>k__BackingField
		return Status



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputStateCallbackInfo
	System.Void set_Status(Epic.OnlineServices.RTCAudio.RTCAudioOutputStatus value)
		this.<Status>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputStateCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputStateCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.RTCAudio.AudioOutputStateCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local4

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = local9

		    T value3 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<RoomName>k__BackingField = local12

		    T value4 = .Value
		      = .
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputStateCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1822DB37B
            endif
		endif
        

		this.Set()
		return

		INSN_1822DB37B:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputStateCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


