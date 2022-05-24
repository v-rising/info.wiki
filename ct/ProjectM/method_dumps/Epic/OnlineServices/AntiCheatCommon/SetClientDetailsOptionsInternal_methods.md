Type: SetClientDetailsOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.SetClientDetailsOptionsInternal
	System.Void set_ClientHandle(System.IntPtr value)
		this.m_ClientHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.SetClientDetailsOptionsInternal
	System.Void set_ClientFlags(Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientFlags value)
		this.m_ClientFlags = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.SetClientDetailsOptionsInternal
	System.Void set_ClientInputMethod(Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientInput value)
		this.m_ClientInputMethod = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.SetClientDetailsOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.SetClientDetailsOptions other)

		if (other != 0)
		    System.IntPtr ClientHandle = other.<ClientHandle>k__BackingField
		    this.m_ClientHandle = ClientHandle
		    Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientFlags ClientFlags = other.<ClientFlags>k__BackingField
		    this.m_ClientFlags = ClientFlags
		    Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientInput ClientInputMethod = other.<ClientInputMethod>k__BackingField
		    this.m_ClientInputMethod = ClientInputMethod
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.SetClientDetailsOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_ClientHandle = local2
		          = other.
		        this.m_ClientFlags = local2
		          = other.
		        this.m_ClientInputMethod = local2
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.SetClientDetailsOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


