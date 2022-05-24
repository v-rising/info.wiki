Type: LobbyInviteReceivedCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfo
	System.String get_InviteId()
		System.String InviteId = this.<InviteId>k__BackingField
		return InviteId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfo
	System.Void set_InviteId(System.String value)
		this.<InviteId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfo
	Epic.OnlineServices.ProductUserId get_TargetUserId()
		Epic.OnlineServices.ProductUserId TargetUserId = this.<TargetUserId>k__BackingField
		return TargetUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfo
	System.Void set_TargetUserId(Epic.OnlineServices.ProductUserId value)
		this.<TargetUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .
		    ulong local3 = 0

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<InviteId>k__BackingField = other

		    T value3 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = other

		    T value4 = .Value
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<TargetUserId>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfo
	System.Void Set(System.Object other)

		if (constant2 == 0)
		endif
        

		if (constant6 == 0)
            goto INSN_1849F425F
        endif

		if ("{il2cpp array field il2cppMethodInfo->}" != other)
            goto INSN_1849F42AB
        endif

		INSN_1849F425F:

		this.Set()
		return

		INSN_1849F42AB:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


