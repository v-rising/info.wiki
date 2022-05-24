Type: JoinLobbyOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyOptionsInternal
	System.Void set_LobbyDetailsHandle(Epic.OnlineServices.Lobby.LobbyDetails value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyOptionsInternal
	System.Void set_PresenceEnabled(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyOptionsInternal
	System.Void set_LocalRTCOptions(Epic.OnlineServices.Lobby.LocalRTCOptions value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LocalRTCOptionsInternal, Epic.OnlineServices.Lobby.LocalRTCOptions>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyOptionsInternal
	System.Void Set(Epic.OnlineServices.Lobby.JoinLobbyOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Lobby.LocalRTCOptions LocalRTCOptions = other.<LocalRTCOptions>k__BackingField

		    this.LocalRTCOptions = LocalRTCOptions
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.JoinLobbyOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


