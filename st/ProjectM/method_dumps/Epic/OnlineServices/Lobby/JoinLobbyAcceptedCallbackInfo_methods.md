Type: JoinLobbyAcceptedCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyAcceptedCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyAcceptedCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyAcceptedCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyAcceptedCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyAcceptedCallbackInfo
	System.UInt64 get_UiEventId()
		System.UInt64 UiEventId = this.<UiEventId>k__BackingField
		return UiEventId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyAcceptedCallbackInfo
	System.Void set_UiEventId(System.UInt64 value)
		this.<UiEventId>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyAcceptedCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyAcceptedCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Lobby.JoinLobbyAcceptedCallbackInfoInternal> other)
		ulong local2 = 0

		if ( != local2)

		    T value = .Value

		    System.Object clientData = .ClientData
		    this.<ClientData>k__BackingField = clientData

		    T value2 = .Value

		    Epic.OnlineServices.ProductUserId localUserId = .LocalUserId
		    this.<LocalUserId>k__BackingField = localUserId

		    T value3 = .Value
		    this.<UiEventId>k__BackingField = local2
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyAcceptedCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184ADD860
            endif
		endif
        
		ulong local2 = 0

		T value = .Value

		System.Object clientData = .ClientData
		this.<ClientData>k__BackingField = clientData

		T value2 = .Value

		Epic.OnlineServices.ProductUserId localUserId = .LocalUserId
		this.<LocalUserId>k__BackingField = localUserId

		T value3 = .Value
		this.<UiEventId>k__BackingField = value3
		return

		INSN_184ADD860:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyAcceptedCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


