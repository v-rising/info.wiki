Type: RegisterEventParamDef


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDef
	System.String get_ParamName()
		System.String ParamName = this.<ParamName>k__BackingField
		return ParamName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDef
	System.Void set_ParamName(System.String value)
		this.<ParamName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDef
	Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType get_ParamType()
		Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType ParamType = this.<ParamType>k__BackingField
		return ParamType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDef
	System.Void set_ParamType(Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType value)
		this.<ParamType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDef
	System.Void Set(System.Nullable`1<Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDefInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ParamName>k__BackingField = local4

		    T value2 = .Value
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDef
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184A0082F
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ParamName>k__BackingField = RegisterEventParamDefInternal

		T value2 = .Value
		return

		INSN_184A0082F:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDef
	System.Void .ctor()

		base..ctor()
		return


