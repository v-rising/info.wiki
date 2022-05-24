Type: UpdateSessionCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo
	System.String get_SessionName()
		System.String SessionName = this.<SessionName>k__BackingField
		return SessionName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo
	System.Void set_SessionName(System.String value)
		this.<SessionName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo
	System.String get_SessionId()
		System.String SessionId = this.<SessionId>k__BackingField
		return SessionId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo
	System.Void set_SessionId(System.String value)
		this.<SessionId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Sessions.UpdateSessionCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local6

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<SessionName>k__BackingField = local11

		    T value4 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<SessionId>k__BackingField = local16
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184A830FB
            endif
		endif
        

		this.Set()
		return

		INSN_184A830FB:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


