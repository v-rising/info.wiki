Type: LobbyDetailsInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.String get_LobbyId()
		System.IntPtr m_LobbyId = this.m_LobbyId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.Void set_LobbyId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	Epic.OnlineServices.ProductUserId get_LobbyOwnerUserId()
		System.IntPtr m_LobbyOwnerUserId = this.m_LobbyOwnerUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.Void set_LobbyOwnerUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	Epic.OnlineServices.Lobby.LobbyPermissionLevel get_PermissionLevel()
		Epic.OnlineServices.Lobby.LobbyPermissionLevel m_PermissionLevel = this.m_PermissionLevel
		return m_PermissionLevel



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.Void set_PermissionLevel(Epic.OnlineServices.Lobby.LobbyPermissionLevel value)
		this.m_PermissionLevel = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.UInt32 get_AvailableSlots()
		System.UInt32 m_AvailableSlots = this.m_AvailableSlots
		return m_AvailableSlots



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.Void set_AvailableSlots(System.UInt32 value)
		this.m_AvailableSlots = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.UInt32 get_MaxMembers()
		System.UInt32 m_MaxMembers = this.m_MaxMembers
		return m_MaxMembers



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.Void set_MaxMembers(System.UInt32 value)
		this.m_MaxMembers = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.Boolean get_AllowInvites()
		System.Int32 m_AllowInvites = this.m_AllowInvites

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.Void set_AllowInvites(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.String get_BucketId()
		System.IntPtr m_BucketId = this.m_BucketId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.Void set_BucketId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.Boolean get_AllowHostMigration()
		System.Int32 m_AllowHostMigration = this.m_AllowHostMigration

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.Void set_AllowHostMigration(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.Boolean get_RTCRoomEnabled()

		if (constant1 == 0)
		endif
        
		System.Int32 m_RTCRoomEnabled = this.m_RTCRoomEnabled

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.Void set_RTCRoomEnabled(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.Void Set(Epic.OnlineServices.Lobby.LobbyDetailsInfo other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Lobby.LobbyPermissionLevel PermissionLevel = other.<PermissionLevel>k__BackingField
		    this.m_PermissionLevel = PermissionLevel
		    System.UInt32 AvailableSlots = other.<AvailableSlots>k__BackingField
		    this.m_AvailableSlots = AvailableSlots
		    System.UInt32 MaxMembers = other.<MaxMembers>k__BackingField
		    this.m_MaxMembers = MaxMembers

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalSet()
		    local17 = local20

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


