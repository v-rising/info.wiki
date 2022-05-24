Type: RegisterPlayersOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersOptionsInternal
	System.Void set_SessionName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersOptionsInternal
	System.Void set_PlayersToRegister(Epic.OnlineServices.ProductUserId[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.ProductUserId>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersOptionsInternal
	System.Void Set(Epic.OnlineServices.Sessions.RegisterPlayersOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.ProductUserId[] PlayersToRegister = other.<PlayersToRegister>k__BackingField

		    this.PlayersToRegister = PlayersToRegister
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersOptionsInternal
	System.Void Set(System.Object other)

		if (constant1 == 0)
		endif
        

		if (other != 0)
            goto INSN_1825BDF85
        endif

		INSN_1825BDF85:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local3 = 0

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


