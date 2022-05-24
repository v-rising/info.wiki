Type: LogPlayerReviveOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerReviveOptionsInternal
	System.Void set_RevivedPlayerHandle(System.IntPtr value)
		this.m_RevivedPlayerHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerReviveOptionsInternal
	System.Void set_ReviverPlayerHandle(System.IntPtr value)
		this.m_ReviverPlayerHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerReviveOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.LogPlayerReviveOptions other)

		if (other != 0)
		    System.IntPtr RevivedPlayerHandle = other.<RevivedPlayerHandle>k__BackingField
		    this.m_RevivedPlayerHandle = RevivedPlayerHandle
		    System.IntPtr ReviverPlayerHandle = other.<ReviverPlayerHandle>k__BackingField
		    this.m_ReviverPlayerHandle = ReviverPlayerHandle
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerReviveOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_RevivedPlayerHandle = local2
		          = other.
		        this.m_ReviverPlayerHandle = local2
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerReviveOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


