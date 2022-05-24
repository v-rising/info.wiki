Type: CloseConnectionsOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.CloseConnectionsOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.CloseConnectionsOptionsInternal
	System.Void set_SocketId(Epic.OnlineServices.P2P.SocketId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.SocketIdInternal, Epic.OnlineServices.P2P.SocketId>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.CloseConnectionsOptionsInternal
	System.Void Set(Epic.OnlineServices.P2P.CloseConnectionsOptions other)

		if (other != 0)

		    if (constant2 == 0)
		    endif
            

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.P2P.SocketId SocketId = other.<SocketId>k__BackingField

		    this.SocketId = SocketId
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.CloseConnectionsOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.CloseConnectionsOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


