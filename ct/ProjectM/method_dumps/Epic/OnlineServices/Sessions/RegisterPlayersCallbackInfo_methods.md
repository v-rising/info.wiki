Type: RegisterPlayersCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfo
	Epic.OnlineServices.ProductUserId[] get_RegisteredPlayers()
		Epic.OnlineServices.ProductUserId[] RegisteredPlayers = this.<RegisteredPlayers>k__BackingField
		return RegisteredPlayers



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfo
	System.Void set_RegisteredPlayers(Epic.OnlineServices.ProductUserId[] value)
		this.<RegisteredPlayers>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfo
	Epic.OnlineServices.ProductUserId[] get_SanctionedPlayers()
		Epic.OnlineServices.ProductUserId[] SanctionedPlayers = this.<SanctionedPlayers>k__BackingField
		return SanctionedPlayers



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfo
	System.Void set_SanctionedPlayers(Epic.OnlineServices.ProductUserId[] value)
		this.<SanctionedPlayers>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value3 = .Value
		      = .
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGetHandle<Epic.OnlineServices.ProductUserId>()
		    this.<RegisteredPlayers>k__BackingField = other

		    T value4 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGetHandle<Epic.OnlineServices.ProductUserId>()
		    this.<SanctionedPlayers>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1825BDE33
            endif
		endif
        

		this.Set()
		return

		INSN_1825BDE33:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


