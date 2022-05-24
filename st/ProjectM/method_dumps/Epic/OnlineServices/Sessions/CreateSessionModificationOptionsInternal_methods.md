Type: CreateSessionModificationOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.CreateSessionModificationOptionsInternal
	System.Void set_SessionName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.CreateSessionModificationOptionsInternal
	System.Void set_BucketId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.CreateSessionModificationOptionsInternal
	System.Void set_MaxPlayers(System.UInt32 value)
		this.m_MaxPlayers = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.CreateSessionModificationOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.CreateSessionModificationOptionsInternal
	System.Void set_PresenceEnabled(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.CreateSessionModificationOptionsInternal
	System.Void set_SessionId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.CreateSessionModificationOptionsInternal
	System.Void set_SanctionsEnabled(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.CreateSessionModificationOptionsInternal
	System.Void Set(Epic.OnlineServices.Sessions.CreateSessionModificationOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 MaxPlayers = other.<MaxPlayers>k__BackingField
		    this.m_MaxPlayers = MaxPlayers

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.CreateSessionModificationOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.CreateSessionModificationOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


