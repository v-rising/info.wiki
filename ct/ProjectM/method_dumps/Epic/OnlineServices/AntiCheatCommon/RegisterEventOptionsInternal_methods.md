Type: RegisterEventOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventOptionsInternal
	System.Void set_EventId(System.UInt32 value)
		this.m_EventId = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventOptionsInternal
	System.Void set_EventName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventOptionsInternal
	System.Void set_EventType(Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventType value)
		this.m_EventType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventOptionsInternal
	System.Void set_ParamDefs(Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDef[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDefInternal, Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDef>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.RegisterEventOptions other)

		if (other != 0)
		    System.UInt32 EventId = other.<EventId>k__BackingField
		    this.m_EventId = EventId

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventType EventType = other.<EventType>k__BackingField
		    this.m_EventType = EventType
		    Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDef[] ParamDefs = other.<ParamDefs>k__BackingField

		    this.ParamDefs = ParamDefs
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


