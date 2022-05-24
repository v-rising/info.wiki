Type: UnregisterPlayersOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersOptionsInternal
	System.Void set_SessionName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersOptionsInternal
	System.Void set_PlayersToUnregister(Epic.OnlineServices.ProductUserId[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.ProductUserId>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersOptionsInternal
	System.Void Set(Epic.OnlineServices.Sessions.UnregisterPlayersOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.ProductUserId[] PlayersToUnregister = other.<PlayersToUnregister>k__BackingField

		    this.PlayersToUnregister = PlayersToUnregister
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


