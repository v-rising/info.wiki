Type: SessionDetailsInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
	System.String get_SessionId()
		System.String SessionId = this.<SessionId>k__BackingField
		return SessionId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
	System.Void set_SessionId(System.String value)
		this.<SessionId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
	System.String get_HostAddress()
		System.String HostAddress = this.<HostAddress>k__BackingField
		return HostAddress



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
	System.Void set_HostAddress(System.String value)
		this.<HostAddress>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
	System.UInt32 get_NumOpenPublicConnections()
		System.UInt32 NumOpenPublicConnections = this.<NumOpenPublicConnections>k__BackingField
		return NumOpenPublicConnections



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
	System.Void set_NumOpenPublicConnections(System.UInt32 value)
		this.<NumOpenPublicConnections>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
	Epic.OnlineServices.Sessions.SessionDetailsSettings get_Settings()
		Epic.OnlineServices.Sessions.SessionDetailsSettings Settings = this.<Settings>k__BackingField
		return Settings



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
	System.Void set_Settings(Epic.OnlineServices.Sessions.SessionDetailsSettings value)
		this.<Settings>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Sessions.SessionDetailsInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<SessionId>k__BackingField = other

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<HostAddress>k__BackingField = other

		    T value3 = .Value
		      = .

		    T value4 = .Value

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal, Epic.OnlineServices.Sessions.SessionDetailsSettings>()
		    this.<Settings>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1848CDB89
            endif
		endif
        

		this.Set()
		return

		INSN_1848CDB89:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
	System.Void .ctor()

		base..ctor()
		return


