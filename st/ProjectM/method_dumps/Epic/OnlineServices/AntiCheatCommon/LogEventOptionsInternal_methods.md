Type: LogEventOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventOptionsInternal
	System.Void set_ClientHandle(System.IntPtr value)
		this.m_ClientHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventOptionsInternal
	System.Void set_EventId(System.UInt32 value)
		this.m_EventId = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventOptionsInternal
	System.Void set_Params(Epic.OnlineServices.AntiCheatCommon.LogEventParamPair[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.LogEventParamPairInternal, Epic.OnlineServices.AntiCheatCommon.LogEventParamPair>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.LogEventOptions other)

		if (other != 0)
		    System.IntPtr ClientHandle = other.<ClientHandle>k__BackingField
		    this.m_ClientHandle = ClientHandle
		    System.UInt32 EventId = other.<EventId>k__BackingField
		    this.m_EventId = EventId
		    Epic.OnlineServices.AntiCheatCommon.LogEventParamPair[] Params = other.<Params>k__BackingField

		    this.Params = Params
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_ClientHandle = local2
		          = other.
		        this.m_EventId = local2
		          = other.

		        this.set_Params()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogEventOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


