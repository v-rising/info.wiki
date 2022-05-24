Type: ProtectMessageOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.ProtectMessageOptionsInternal
	System.Void set_ClientHandle(System.IntPtr value)
		this.m_ClientHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.ProtectMessageOptionsInternal
	System.Void set_Data(System.Byte[] value)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Byte>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.ProtectMessageOptionsInternal
	System.Void set_OutBufferSizeBytes(System.UInt32 value)
		this.m_OutBufferSizeBytes = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.ProtectMessageOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatServer.ProtectMessageOptions other)

		if (other != 0)
		    System.IntPtr ClientHandle = other.<ClientHandle>k__BackingField
		    this.m_ClientHandle = ClientHandle
		    System.Byte[] Data = other.<Data>k__BackingField

		    this.Data = Data
		    System.UInt32 OutBufferSizeBytes = other.<OutBufferSizeBytes>k__BackingField
		    this.m_OutBufferSizeBytes = OutBufferSizeBytes
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.ProtectMessageOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_ClientHandle = local2
		          = other.

		        this.set_Data()
		          = other.
		        this.m_OutBufferSizeBytes = local2
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.ProtectMessageOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


