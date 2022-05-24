Type: GetNextReceivedPacketSizeOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.GetNextReceivedPacketSizeOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.GetNextReceivedPacketSizeOptionsInternal
	System.Void set_RequestedChannel(System.Nullable`1<System.Byte> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Byte>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.GetNextReceivedPacketSizeOptionsInternal
	System.Void Set(Epic.OnlineServices.P2P.GetNextReceivedPacketSizeOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Nullable`1<System.Byte> RequestedChannel = other.<RequestedChannel>k__BackingField

		    this.RequestedChannel = RequestedChannel
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.GetNextReceivedPacketSizeOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.GetNextReceivedPacketSizeOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


