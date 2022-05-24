Type: RejectInviteCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RejectInviteCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RejectInviteCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RejectInviteCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RejectInviteCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RejectInviteCallbackInfo
	System.String get_InviteId()
		System.String InviteId = this.<InviteId>k__BackingField
		return InviteId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RejectInviteCallbackInfo
	System.Void set_InviteId(System.String value)
		this.<InviteId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RejectInviteCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RejectInviteCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Lobby.RejectInviteCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local5

		    T value3 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<InviteId>k__BackingField = local9
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RejectInviteCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184A01CAE
            endif
		endif
        

		T value = .Value

		T value2 = .Value
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = RejectInviteCallbackInfoInternal

		T value3 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<InviteId>k__BackingField = RejectInviteCallbackInfoInternal
		return

		INSN_184A01CAE:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RejectInviteCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


