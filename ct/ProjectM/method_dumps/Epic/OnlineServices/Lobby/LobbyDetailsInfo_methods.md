Type: LobbyDetailsInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.String get_LobbyId()
		System.String LobbyId = this.<LobbyId>k__BackingField
		return LobbyId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.Void set_LobbyId(System.String value)
		this.<LobbyId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	Epic.OnlineServices.ProductUserId get_LobbyOwnerUserId()
		Epic.OnlineServices.ProductUserId LobbyOwnerUserId = this.<LobbyOwnerUserId>k__BackingField
		return LobbyOwnerUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.Void set_LobbyOwnerUserId(Epic.OnlineServices.ProductUserId value)
		this.<LobbyOwnerUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	Epic.OnlineServices.Lobby.LobbyPermissionLevel get_PermissionLevel()
		Epic.OnlineServices.Lobby.LobbyPermissionLevel PermissionLevel = this.<PermissionLevel>k__BackingField
		return PermissionLevel



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.Void set_PermissionLevel(Epic.OnlineServices.Lobby.LobbyPermissionLevel value)
		this.<PermissionLevel>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.UInt32 get_AvailableSlots()
		System.UInt32 AvailableSlots = this.<AvailableSlots>k__BackingField
		return AvailableSlots



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.Void set_AvailableSlots(System.UInt32 value)
		this.<AvailableSlots>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.UInt32 get_MaxMembers()
		System.UInt32 MaxMembers = this.<MaxMembers>k__BackingField
		return MaxMembers



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.Void set_MaxMembers(System.UInt32 value)
		this.<MaxMembers>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.Boolean get_AllowInvites()
		System.Boolean AllowInvites = this.<AllowInvites>k__BackingField
		return AllowInvites



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.Void set_AllowInvites(System.Boolean value)
		this.<AllowInvites>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.String get_BucketId()
		System.String BucketId = this.<BucketId>k__BackingField
		return BucketId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.Void set_BucketId(System.String value)
		this.<BucketId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.Boolean get_AllowHostMigration()
		System.Boolean AllowHostMigration = this.<AllowHostMigration>k__BackingField
		return AllowHostMigration



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.Void set_AllowHostMigration(System.Boolean value)
		this.<AllowHostMigration>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.Boolean get_RTCRoomEnabled()
		System.Boolean RTCRoomEnabled = this.<RTCRoomEnabled>k__BackingField
		return RTCRoomEnabled



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.Void set_RTCRoomEnabled(System.Boolean value)
		this.<RTCRoomEnabled>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<LobbyId>k__BackingField = other

		    T value2 = .Value
		      = .
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LobbyOwnerUserId>k__BackingField = other

		    T value3 = .Value
		      = .

		    T value4 = .Value
		      = .
		    this.<AvailableSlots>k__BackingField = value4

		    T value5 = .Value
		      = .

		    T value6 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<AllowInvites>k__BackingField = boolean3

		    T value7 = .Value
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<BucketId>k__BackingField = other

		    T value8 = .Value

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<AllowHostMigration>k__BackingField = boolean5

		    T value9 = .Value

		    if (constant62 == 0)
		    endif
            

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<RTCRoomEnabled>k__BackingField = boolean6
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182450941
            endif
		endif
        

		this.Set()
		return

		INSN_182450941:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
	System.Void .ctor()

		base..ctor()
		return


