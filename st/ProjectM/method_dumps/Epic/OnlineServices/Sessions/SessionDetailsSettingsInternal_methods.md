Type: SessionDetailsSettingsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal
	System.String get_BucketId()
		System.IntPtr m_BucketId = this.m_BucketId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal
	System.Void set_BucketId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal
	System.UInt32 get_NumPublicConnections()
		System.UInt32 m_NumPublicConnections = this.m_NumPublicConnections
		return m_NumPublicConnections



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal
	System.Void set_NumPublicConnections(System.UInt32 value)
		this.m_NumPublicConnections = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal
	System.Boolean get_AllowJoinInProgress()
		System.Int32 m_AllowJoinInProgress = this.m_AllowJoinInProgress

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal
	System.Void set_AllowJoinInProgress(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal
	Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel get_PermissionLevel()
		Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel m_PermissionLevel = this.m_PermissionLevel
		return m_PermissionLevel



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal
	System.Void set_PermissionLevel(Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel value)
		this.m_PermissionLevel = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal
	System.Boolean get_InvitesAllowed()
		System.Int32 m_InvitesAllowed = this.m_InvitesAllowed

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal
	System.Void set_InvitesAllowed(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal
	System.Boolean get_SanctionsEnabled()
		System.Int32 m_SanctionsEnabled = this.m_SanctionsEnabled

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal
	System.Void set_SanctionsEnabled(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal
	System.Void Set(Epic.OnlineServices.Sessions.SessionDetailsSettings other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 NumPublicConnections = other.<NumPublicConnections>k__BackingField
		    this.m_NumPublicConnections = NumPublicConnections

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel PermissionLevel = other.<PermissionLevel>k__BackingField
		    this.m_PermissionLevel = PermissionLevel
		    local6 = local10

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		    local6 = local13

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


