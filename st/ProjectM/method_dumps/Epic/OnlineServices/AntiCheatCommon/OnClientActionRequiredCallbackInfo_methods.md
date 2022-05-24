Type: OnClientActionRequiredCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo
	System.IntPtr get_ClientHandle()
		System.IntPtr ClientHandle = this.<ClientHandle>k__BackingField
		return ClientHandle



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo
	System.Void set_ClientHandle(System.IntPtr value)
		this.<ClientHandle>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo
	Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAction get_ClientAction()
		Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAction ClientAction = this.<ClientAction>k__BackingField
		return ClientAction



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo
	System.Void set_ClientAction(Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAction value)
		this.<ClientAction>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo
	Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientActionReason get_ActionReasonCode()
		Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientActionReason ActionReasonCode = this.<ActionReasonCode>k__BackingField
		return ActionReasonCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo
	System.Void set_ActionReasonCode(Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientActionReason value)
		this.<ActionReasonCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo
	System.String get_ActionReasonDetailsString()
		System.String ActionReasonDetailsString = this.<ActionReasonDetailsString>k__BackingField
		return ActionReasonDetailsString



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo
	System.Void set_ActionReasonDetailsString(System.String value)
		this.<ActionReasonDetailsString>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local4

		    T value2 = .Value

		    T value3 = .Value
		      = .

		    T value4 = .Value
		      = .
		    this.<ActionReasonCode>k__BackingField = value4

		    T value5 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ActionReasonDetailsString>k__BackingField = local12
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184D21EF0
            endif
		endif
        

		T value = .Value
		  = .
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = OnClientActionRequiredCallbackInfoInternal

		T value2 = .Value

		T value3 = .Value
		  = .

		T value4 = .Value
		  = .
		this.<ActionReasonCode>k__BackingField = value4

		T value5 = .Value
		  = .

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ActionReasonDetailsString>k__BackingField = OnClientActionRequiredCallbackInfoInternal
		return

		INSN_184D21EF0:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


