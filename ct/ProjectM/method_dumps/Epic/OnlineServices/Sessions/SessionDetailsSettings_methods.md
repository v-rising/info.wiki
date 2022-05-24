Type: SessionDetailsSettings


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
	System.String get_BucketId()
		System.String BucketId = this.<BucketId>k__BackingField
		return BucketId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
	System.Void set_BucketId(System.String value)
		this.<BucketId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
	System.UInt32 get_NumPublicConnections()
		System.UInt32 NumPublicConnections = this.<NumPublicConnections>k__BackingField
		return NumPublicConnections



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
	System.Void set_NumPublicConnections(System.UInt32 value)
		this.<NumPublicConnections>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
	System.Boolean get_AllowJoinInProgress()
		System.Boolean AllowJoinInProgress = this.<AllowJoinInProgress>k__BackingField
		return AllowJoinInProgress



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
	System.Void set_AllowJoinInProgress(System.Boolean value)
		this.<AllowJoinInProgress>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
	Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel get_PermissionLevel()
		Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel PermissionLevel = this.<PermissionLevel>k__BackingField
		return PermissionLevel



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
	System.Void set_PermissionLevel(Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel value)
		this.<PermissionLevel>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
	System.Boolean get_InvitesAllowed()
		System.Boolean InvitesAllowed = this.<InvitesAllowed>k__BackingField
		return InvitesAllowed



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
	System.Void set_InvitesAllowed(System.Boolean value)
		this.<InvitesAllowed>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
	System.Boolean get_SanctionsEnabled()
		System.Boolean SanctionsEnabled = this.<SanctionsEnabled>k__BackingField
		return SanctionsEnabled



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
	System.Void set_SanctionsEnabled(System.Boolean value)
		this.<SanctionsEnabled>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<BucketId>k__BackingField = other

		    T value2 = .Value
		      = .

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<AllowJoinInProgress>k__BackingField = boolean2

		    T value4 = .Value
		      = .

		    T value5 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<InvitesAllowed>k__BackingField = boolean3

		    T value6 = .Value

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<SanctionsEnabled>k__BackingField = boolean4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182127D59
            endif
		endif
        

		this.Set()
		return

		INSN_182127D59:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
	System.Void .ctor()

		base..ctor()
		return


