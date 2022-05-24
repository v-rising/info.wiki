Type: LogGameRoundEndOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundEndOptionsInternal
	System.Void set_WinningTeamId(System.UInt32 value)
		this.m_WinningTeamId = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundEndOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.LogGameRoundEndOptions other)

		if (other != 0)
		    System.UInt32 WinningTeamId = other.<WinningTeamId>k__BackingField
		    this.m_WinningTeamId = WinningTeamId
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundEndOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_WinningTeamId = other
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundEndOptionsInternal
	System.Void Dispose()


