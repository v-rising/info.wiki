Type: OnMessageToClientCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfo
	System.IntPtr get_ClientHandle()
		System.IntPtr ClientHandle = this.<ClientHandle>k__BackingField
		return ClientHandle



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfo
	System.Void set_ClientHandle(System.IntPtr value)
		this.<ClientHandle>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfo
	System.Byte[] get_MessageData()
		System.Byte[] MessageData = this.<MessageData>k__BackingField
		return MessageData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfo
	System.Void set_MessageData(System.Byte[] value)
		this.<MessageData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local4

		    T value2 = .Value

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<System.Byte>()
		    this.<MessageData>k__BackingField = local10
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1835DE058
            endif
		endif
        

		T value = .Value
		  = .
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = OnMessageToClientCallbackInfoInternal

		T value2 = .Value

		T value3 = .Value
		  = .

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<System.Byte>()
		this.<MessageData>k__BackingField = OnMessageToClientCallbackInfoInternal
		return

		INSN_1835DE058:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


