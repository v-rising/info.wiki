Type: ActiveSessionInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfo
	System.String get_SessionName()
		System.String SessionName = this.<SessionName>k__BackingField
		return SessionName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfo
	System.Void set_SessionName(System.String value)
		this.<SessionName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfo
	Epic.OnlineServices.Sessions.OnlineSessionState get_State()
		Epic.OnlineServices.Sessions.OnlineSessionState State = this.<State>k__BackingField
		return State



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfo
	System.Void set_State(Epic.OnlineServices.Sessions.OnlineSessionState value)
		this.<State>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfo
	Epic.OnlineServices.Sessions.SessionDetailsInfo get_SessionDetails()
		Epic.OnlineServices.Sessions.SessionDetailsInfo SessionDetails = this.<SessionDetails>k__BackingField
		return SessionDetails



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfo
	System.Void set_SessionDetails(Epic.OnlineServices.Sessions.SessionDetailsInfo value)
		this.<SessionDetails>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Sessions.ActiveSessionInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<SessionName>k__BackingField = other

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = other

		    T value3 = .Value
		      = .

		    T value4 = .Value

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.SessionDetailsInfoInternal, Epic.OnlineServices.Sessions.SessionDetailsInfo>()
		    this.<SessionDetails>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18494DBF9
            endif
		endif
        

		this.Set()
		return

		INSN_18494DBF9:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSessionInfo
	System.Void .ctor()

		base..ctor()
		return


