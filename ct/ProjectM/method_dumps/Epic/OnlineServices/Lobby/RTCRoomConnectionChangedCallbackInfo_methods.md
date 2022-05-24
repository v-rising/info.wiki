Type: RTCRoomConnectionChangedCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfo
	System.String get_LobbyId()
		System.String LobbyId = this.<LobbyId>k__BackingField
		return LobbyId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfo
	System.Void set_LobbyId(System.String value)
		this.<LobbyId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfo
	System.Boolean get_IsConnected()
		System.Boolean IsConnected = this.<IsConnected>k__BackingField
		return IsConnected



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfo
	System.Void set_IsConnected(System.Boolean value)
		this.<IsConnected>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfo
	Epic.OnlineServices.Result get_DisconnectReason()
		Epic.OnlineServices.Result DisconnectReason = this.<DisconnectReason>k__BackingField
		return DisconnectReason



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfo
	System.Void set_DisconnectReason(Epic.OnlineServices.Result value)
		this.<DisconnectReason>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<LobbyId>k__BackingField = other

		    T value3 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = other

		    T value4 = .Value
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<IsConnected>k__BackingField = boolean4

		    T value5 = .Value
		      = .
		    this.<DisconnectReason>k__BackingField = value5
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1828F788B
            endif
		endif
        

		this.Set()
		return

		INSN_1828F788B:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


