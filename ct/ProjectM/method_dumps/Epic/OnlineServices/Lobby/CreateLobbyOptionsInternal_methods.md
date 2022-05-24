Type: CreateLobbyOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.CreateLobbyOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.CreateLobbyOptionsInternal
	System.Void set_MaxLobbyMembers(System.UInt32 value)
		this.m_MaxLobbyMembers = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.CreateLobbyOptionsInternal
	System.Void set_PermissionLevel(Epic.OnlineServices.Lobby.LobbyPermissionLevel value)
		this.m_PermissionLevel = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.CreateLobbyOptionsInternal
	System.Void set_PresenceEnabled(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.CreateLobbyOptionsInternal
	System.Void set_AllowInvites(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.CreateLobbyOptionsInternal
	System.Void set_BucketId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.CreateLobbyOptionsInternal
	System.Void set_DisableHostMigration(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.CreateLobbyOptionsInternal
	System.Void set_EnableRTCRoom(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.CreateLobbyOptionsInternal
	System.Void set_LocalRTCOptions(Epic.OnlineServices.Lobby.LocalRTCOptions value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LocalRTCOptionsInternal, Epic.OnlineServices.Lobby.LocalRTCOptions>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.CreateLobbyOptionsInternal
	System.Void set_LobbyId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.CreateLobbyOptionsInternal
	System.Void Set(Epic.OnlineServices.Lobby.CreateLobbyOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 MaxLobbyMembers = other.<MaxLobbyMembers>k__BackingField
		    this.m_MaxLobbyMembers = MaxLobbyMembers
		    Epic.OnlineServices.Lobby.LobbyPermissionLevel PermissionLevel = other.<PermissionLevel>k__BackingField
		    this.m_PermissionLevel = PermissionLevel

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    local7 = local10

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalSet()
		    local16 = local19

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Lobby.LocalRTCOptions LocalRTCOptions = other.<LocalRTCOptions>k__BackingField

		    this.LocalRTCOptions = LocalRTCOptions

		    System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.CreateLobbyOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.CreateLobbyOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


