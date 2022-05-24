Type: RegisterEventParamDefInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDefInternal
	System.String get_ParamName()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDefInternal
	System.Void set_ParamName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDefInternal
	Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType get_ParamType()
		Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType m_ParamType = this.m_ParamType
		return m_ParamType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDefInternal
	System.Void set_ParamType(Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType value)
		this.m_ParamType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDefInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDef other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType ParamType = other.<ParamType>k__BackingField
		    this.m_ParamType = ParamType
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDefInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDefInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


