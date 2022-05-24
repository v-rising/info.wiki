Type: ReceiveMessageFromServerOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromServerOptionsInternal
	System.Void set_Data(System.Byte[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Byte>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromServerOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromServerOptions other)

		if (other != 0)
		    System.Byte[] Data = other.<Data>k__BackingField

		    this.Data = Data
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromServerOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_Data()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromServerOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


