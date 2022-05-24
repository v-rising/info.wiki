Type: ActiveSessionInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfoInternal
	System.String get_SessionName()
		System.IntPtr m_SessionName = this.m_SessionName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfoInternal
	System.Void set_SessionName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfoInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfoInternal
	Epic.OnlineServices.Sessions.OnlineSessionState get_State()
		Epic.OnlineServices.Sessions.OnlineSessionState m_State = this.m_State
		return m_State



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfoInternal
	System.Void set_State(Epic.OnlineServices.Sessions.OnlineSessionState value)
		this.m_State = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfoInternal
	Epic.OnlineServices.Sessions.SessionDetailsInfo get_SessionDetails()
		System.IntPtr m_SessionDetails = this.m_SessionDetails

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.SessionDetailsInfoInternal, Epic.OnlineServices.Sessions.SessionDetailsInfo>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfoInternal
	System.Void set_SessionDetails(Epic.OnlineServices.Sessions.SessionDetailsInfo value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionDetailsInfoInternal, Epic.OnlineServices.Sessions.SessionDetailsInfo>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfoInternal
	System.Void Set(Epic.OnlineServices.Sessions.ActiveSessionInfo other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Sessions.OnlineSessionState State = other.<State>k__BackingField
		    this.m_State = State
		    Epic.OnlineServices.Sessions.SessionDetailsInfo SessionDetails = other.<SessionDetails>k__BackingField

		    this.SessionDetails = SessionDetails
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfoInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfoInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


