Type: OnClientAuthStatusChangedCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfo
	System.IntPtr get_ClientHandle()
		System.IntPtr ClientHandle = this.<ClientHandle>k__BackingField
		return ClientHandle



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfo
	System.Void set_ClientHandle(System.IntPtr value)
		this.<ClientHandle>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfo
	Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAuthStatus get_ClientAuthStatus()
		Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAuthStatus ClientAuthStatus = this.<ClientAuthStatus>k__BackingField
		return ClientAuthStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfo
	System.Void set_ClientAuthStatus(Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAuthStatus value)
		this.<ClientAuthStatus>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local4

		    T value2 = .Value

		    T value3 = .Value
		    this.<ClientAuthStatus>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184D22362
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = OnClientAuthStatusChangedCallbackInfoInternal

		T value2 = .Value

		T value3 = .Value
		this.<ClientAuthStatus>k__BackingField = value3
		return

		INSN_184D22362:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


