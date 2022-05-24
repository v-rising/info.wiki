Type: LeaveLobbyCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LeaveLobbyCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LeaveLobbyCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LeaveLobbyCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LeaveLobbyCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LeaveLobbyCallbackInfo
	System.String get_LobbyId()
		System.String LobbyId = this.<LobbyId>k__BackingField
		return LobbyId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LeaveLobbyCallbackInfo
	System.Void set_LobbyId(System.String value)
		this.<LobbyId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LeaveLobbyCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LeaveLobbyCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Lobby.LeaveLobbyCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local5

		    T value3 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<LobbyId>k__BackingField = local9
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LeaveLobbyCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1824434DE
            endif
		endif
        

		T value = .Value

		T value2 = .Value
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = LeaveLobbyCallbackInfoInternal

		T value3 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<LobbyId>k__BackingField = LeaveLobbyCallbackInfoInternal
		return

		INSN_1824434DE:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LeaveLobbyCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


