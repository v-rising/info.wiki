Type: LobbyUpdateReceivedCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyUpdateReceivedCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyUpdateReceivedCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyUpdateReceivedCallbackInfo
	System.String get_LobbyId()
		System.String LobbyId = this.<LobbyId>k__BackingField
		return LobbyId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyUpdateReceivedCallbackInfo
	System.Void set_LobbyId(System.String value)
		this.<LobbyId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyUpdateReceivedCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyUpdateReceivedCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Lobby.LobbyUpdateReceivedCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local4

		    T value2 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<LobbyId>k__BackingField = local9
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyUpdateReceivedCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184C1B181
            endif
		endif
        

		T value = .Value
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = LobbyUpdateReceivedCallbackInfoInternal

		T value2 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<LobbyId>k__BackingField = LobbyUpdateReceivedCallbackInfoInternal
		return

		INSN_184C1B181:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyUpdateReceivedCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


