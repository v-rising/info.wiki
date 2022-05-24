Type: LobbyMemberStatusReceivedCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfo
	System.String get_LobbyId()
		System.String LobbyId = this.<LobbyId>k__BackingField
		return LobbyId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfo
	System.Void set_LobbyId(System.String value)
		this.<LobbyId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfo
	Epic.OnlineServices.ProductUserId get_TargetUserId()
		Epic.OnlineServices.ProductUserId TargetUserId = this.<TargetUserId>k__BackingField
		return TargetUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfo
	System.Void set_TargetUserId(Epic.OnlineServices.ProductUserId value)
		this.<TargetUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfo
	Epic.OnlineServices.Lobby.LobbyMemberStatus get_CurrentStatus()
		Epic.OnlineServices.Lobby.LobbyMemberStatus CurrentStatus = this.<CurrentStatus>k__BackingField
		return CurrentStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfo
	System.Void set_CurrentStatus(Epic.OnlineServices.Lobby.LobbyMemberStatus value)
		this.<CurrentStatus>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local4

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<LobbyId>k__BackingField = local9

		    T value3 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<TargetUserId>k__BackingField = local13

		    T value4 = .Value
		      = .
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182454BFB
            endif
		endif
        

		this.Set()
		return

		INSN_182454BFB:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


