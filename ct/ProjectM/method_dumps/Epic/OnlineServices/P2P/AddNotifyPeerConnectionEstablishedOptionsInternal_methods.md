Type: AddNotifyPeerConnectionEstablishedOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.AddNotifyPeerConnectionEstablishedOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.AddNotifyPeerConnectionEstablishedOptionsInternal
	System.Void set_SocketId(Epic.OnlineServices.P2P.SocketId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.SocketIdInternal, Epic.OnlineServices.P2P.SocketId>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.AddNotifyPeerConnectionEstablishedOptionsInternal
	System.Void Set(Epic.OnlineServices.P2P.AddNotifyPeerConnectionEstablishedOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.P2P.SocketId SocketId = other.<SocketId>k__BackingField

		    this.SocketId = SocketId
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.AddNotifyPeerConnectionEstablishedOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.AddNotifyPeerConnectionEstablishedOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


