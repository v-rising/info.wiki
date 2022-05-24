Type: QueryJoinRoomTokenCompleteCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	System.String get_RoomName()
		System.String RoomName = this.<RoomName>k__BackingField
		return RoomName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	System.Void set_RoomName(System.String value)
		this.<RoomName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	System.String get_ClientBaseUrl()
		System.String ClientBaseUrl = this.<ClientBaseUrl>k__BackingField
		return ClientBaseUrl



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	System.Void set_ClientBaseUrl(System.String value)
		this.<ClientBaseUrl>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	System.UInt32 get_QueryId()
		System.UInt32 QueryId = this.<QueryId>k__BackingField
		return QueryId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	System.Void set_QueryId(System.UInt32 value)
		this.<QueryId>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	System.UInt32 get_TokenCount()
		System.UInt32 TokenCount = this.<TokenCount>k__BackingField
		return TokenCount



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	System.Void set_TokenCount(System.UInt32 value)
		this.<TokenCount>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<RoomName>k__BackingField = other

		    T value4 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientBaseUrl>k__BackingField = other

		    T value5 = .Value
		    this.<QueryId>k__BackingField = value5

		    T value6 = .Value
		    this.<TokenCount>k__BackingField = value6
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184AF5349
            endif
		endif
        

		this.Set()
		return

		INSN_184AF5349:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


