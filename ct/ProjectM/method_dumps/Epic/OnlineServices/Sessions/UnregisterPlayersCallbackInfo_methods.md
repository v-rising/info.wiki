Type: UnregisterPlayersCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfo
	Epic.OnlineServices.ProductUserId[] get_UnregisteredPlayers()
		Epic.OnlineServices.ProductUserId[] UnregisteredPlayers = this.<UnregisteredPlayers>k__BackingField
		return UnregisteredPlayers



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfo
	System.Void set_UnregisteredPlayers(Epic.OnlineServices.ProductUserId[] value)
		this.<UnregisteredPlayers>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local6

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGetHandle<Epic.OnlineServices.ProductUserId>()
		    this.<UnregisteredPlayers>k__BackingField = local11
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_181DCC253
            endif
		endif
        

		T value = .Value

		T value2 = .Value
		  = .
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = UnregisterPlayersCallbackInfoInternal

		T value3 = .Value
		  = .

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGetHandle<Epic.OnlineServices.ProductUserId>()
		this.<UnregisteredPlayers>k__BackingField = UnregisterPlayersCallbackInfoInternal
		return

		INSN_181DCC253:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


