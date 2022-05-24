Type: LogEventParamPairInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairInternal
	Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue get_ParamValue()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValueInternal, Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue>()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairInternal
	System.Void set_ParamValue(Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValueInternal>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.LogEventParamPair other)

		if (other != 0)
		    Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue ParamValue = other.<ParamValue>k__BackingField

		    this.ParamValue = ParamValue
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_ParamValue()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose<Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValueInternal>()
		return


