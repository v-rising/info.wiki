Type: CopyUserTokenByIndexOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.CopyUserTokenByIndexOptionsInternal
	System.Void set_UserTokenIndex(System.UInt32 value)
		this.m_UserTokenIndex = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.CopyUserTokenByIndexOptionsInternal
	System.Void set_QueryId(System.UInt32 value)
		this.m_QueryId = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.CopyUserTokenByIndexOptionsInternal
	System.Void Set(Epic.OnlineServices.RTCAdmin.CopyUserTokenByIndexOptions other)

		if (other != 0)
		    System.UInt32 UserTokenIndex = other.<UserTokenIndex>k__BackingField
		    this.m_UserTokenIndex = UserTokenIndex
		    System.UInt32 QueryId = other.<QueryId>k__BackingField
		    this.m_QueryId = QueryId
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.CopyUserTokenByIndexOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_UserTokenIndex = local2
		          = other.
		        this.m_QueryId = local2
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.CopyUserTokenByIndexOptionsInternal
	System.Void Dispose()


