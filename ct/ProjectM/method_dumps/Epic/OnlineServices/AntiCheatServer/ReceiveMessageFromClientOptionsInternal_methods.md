Type: ReceiveMessageFromClientOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.ReceiveMessageFromClientOptionsInternal
	System.Void set_ClientHandle(System.IntPtr value)
		this.m_ClientHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.ReceiveMessageFromClientOptionsInternal
	System.Void set_Data(System.Byte[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Byte>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.ReceiveMessageFromClientOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatServer.ReceiveMessageFromClientOptions other)

		if (other != 0)
		    System.IntPtr ClientHandle = other.<ClientHandle>k__BackingField
		    this.m_ClientHandle = ClientHandle
		    System.Byte[] Data = other.<Data>k__BackingField

		    this.Data = Data
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.ReceiveMessageFromClientOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_ClientHandle = local2
		          = other.

		        this.set_Data()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.ReceiveMessageFromClientOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


