Type: LogPlayerDespawnOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerDespawnOptionsInternal
	System.Void set_DespawnedPlayerHandle(System.IntPtr value)
		this.m_DespawnedPlayerHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerDespawnOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.LogPlayerDespawnOptions other)

		if (other != 0)
		    System.IntPtr DespawnedPlayerHandle = other.<DespawnedPlayerHandle>k__BackingField
		    this.m_DespawnedPlayerHandle = DespawnedPlayerHandle
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerDespawnOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_DespawnedPlayerHandle = other
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerDespawnOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


