Type: SessionDetailsInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfoInternal
	System.String get_SessionId()
		System.IntPtr m_SessionId = this.m_SessionId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfoInternal
	System.Void set_SessionId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfoInternal
	System.String get_HostAddress()
		System.IntPtr m_HostAddress = this.m_HostAddress

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfoInternal
	System.Void set_HostAddress(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfoInternal
	System.UInt32 get_NumOpenPublicConnections()
		System.UInt32 m_NumOpenPublicConnections = this.m_NumOpenPublicConnections
		return m_NumOpenPublicConnections



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfoInternal
	System.Void set_NumOpenPublicConnections(System.UInt32 value)
		this.m_NumOpenPublicConnections = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfoInternal
	Epic.OnlineServices.Sessions.SessionDetailsSettings get_Settings()
		System.IntPtr m_Settings = this.m_Settings

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal, Epic.OnlineServices.Sessions.SessionDetailsSettings>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfoInternal
	System.Void set_Settings(Epic.OnlineServices.Sessions.SessionDetailsSettings value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal, Epic.OnlineServices.Sessions.SessionDetailsSettings>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfoInternal
	System.Void Set(Epic.OnlineServices.Sessions.SessionDetailsInfo other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 NumOpenPublicConnections = other.<NumOpenPublicConnections>k__BackingField
		    this.m_NumOpenPublicConnections = NumOpenPublicConnections
		    Epic.OnlineServices.Sessions.SessionDetailsSettings Settings = other.<Settings>k__BackingField

		    this.Settings = Settings
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfoInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfoInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


