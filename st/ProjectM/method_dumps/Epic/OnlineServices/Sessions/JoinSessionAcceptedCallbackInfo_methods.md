Type: JoinSessionAcceptedCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.JoinSessionAcceptedCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.JoinSessionAcceptedCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.JoinSessionAcceptedCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.JoinSessionAcceptedCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.JoinSessionAcceptedCallbackInfo
	System.UInt64 get_UiEventId()
		System.UInt64 UiEventId = this.<UiEventId>k__BackingField
		return UiEventId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.JoinSessionAcceptedCallbackInfo
	System.Void set_UiEventId(System.UInt64 value)
		this.<UiEventId>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.JoinSessionAcceptedCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.JoinSessionAcceptedCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Sessions.JoinSessionAcceptedCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local4

		    T value2 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = local9

		    T value3 = .Value
		    this.<UiEventId>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.JoinSessionAcceptedCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1849DB19F
            endif
		endif
        

		T value = .Value
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = JoinSessionAcceptedCallbackInfoInternal

		T value2 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		this.<LocalUserId>k__BackingField = JoinSessionAcceptedCallbackInfoInternal

		T value3 = .Value
		this.<UiEventId>k__BackingField = value3
		return

		INSN_1849DB19F:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.JoinSessionAcceptedCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


