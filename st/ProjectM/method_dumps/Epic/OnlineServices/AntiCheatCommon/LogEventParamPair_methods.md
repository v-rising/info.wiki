Type: LogEventParamPair


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPair
	Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue get_ParamValue()
		Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue ParamValue = this.<ParamValue>k__BackingField
		return ParamValue



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPair
	System.Void set_ParamValue(Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue value)
		this.<ParamValue>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPair
	System.Void Set(System.Nullable`1<Epic.OnlineServices.AntiCheatCommon.LogEventParamPairInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValueInternal, Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue>()
		    this.<ParamValue>k__BackingField = local4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPair
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184C22427
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValueInternal, Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue>()
		this.<ParamValue>k__BackingField = LogEventParamPairInternal
		return

		INSN_184C22427:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPair
	System.Void .ctor()

		base..ctor()
		return


