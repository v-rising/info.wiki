Type: SessionModificationSetMaxPlayersOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModificationSetMaxPlayersOptionsInternal
	System.Void set_MaxPlayers(System.UInt32 value)
		this.m_MaxPlayers = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModificationSetMaxPlayersOptionsInternal
	System.Void Set(Epic.OnlineServices.Sessions.SessionModificationSetMaxPlayersOptions other)

		if (other != 0)
		    System.UInt32 MaxPlayers = other.<MaxPlayers>k__BackingField
		    this.m_MaxPlayers = MaxPlayers
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModificationSetMaxPlayersOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_MaxPlayers = other
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModificationSetMaxPlayersOptionsInternal
	System.Void Dispose()


