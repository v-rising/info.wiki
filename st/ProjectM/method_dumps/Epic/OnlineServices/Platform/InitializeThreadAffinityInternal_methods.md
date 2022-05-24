Type: InitializeThreadAffinityInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeThreadAffinityInternal
	System.UInt64 get_NetworkWork()
		System.UInt64 m_NetworkWork = this.m_NetworkWork
		return m_NetworkWork



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeThreadAffinityInternal
	System.Void set_NetworkWork(System.UInt64 value)
		this.m_NetworkWork = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeThreadAffinityInternal
	System.UInt64 get_StorageIo()
		System.UInt64 m_StorageIo = this.m_StorageIo
		return m_StorageIo



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeThreadAffinityInternal
	System.Void set_StorageIo(System.UInt64 value)
		this.m_StorageIo = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeThreadAffinityInternal
	System.UInt64 get_WebSocketIo()
		System.UInt64 m_WebSocketIo = this.m_WebSocketIo
		return m_WebSocketIo



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeThreadAffinityInternal
	System.Void set_WebSocketIo(System.UInt64 value)
		this.m_WebSocketIo = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeThreadAffinityInternal
	System.UInt64 get_P2PIo()
		System.UInt64 m_P2PIo = this.m_P2PIo
		return m_P2PIo



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeThreadAffinityInternal
	System.Void set_P2PIo(System.UInt64 value)
		this.m_P2PIo = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeThreadAffinityInternal
	System.UInt64 get_HttpRequestIo()
		System.UInt64 m_HttpRequestIo = this.m_HttpRequestIo
		return m_HttpRequestIo



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeThreadAffinityInternal
	System.Void set_HttpRequestIo(System.UInt64 value)
		this.m_HttpRequestIo = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeThreadAffinityInternal
	System.Void Set(Epic.OnlineServices.Platform.InitializeThreadAffinity other)

		if (other != 0)
		    System.UInt64 NetworkWork = other.<NetworkWork>k__BackingField
		    this.m_NetworkWork = NetworkWork
		    System.UInt64 StorageIo = other.<StorageIo>k__BackingField
		    this.m_StorageIo = StorageIo
		    System.UInt64 WebSocketIo = other.<WebSocketIo>k__BackingField
		    this.m_WebSocketIo = WebSocketIo
		    System.UInt64 P2PIo = other.<P2PIo>k__BackingField
		    this.m_P2PIo = P2PIo
		    System.UInt64 HttpRequestIo = other.<HttpRequestIo>k__BackingField
		    this.m_HttpRequestIo = HttpRequestIo
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeThreadAffinityInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_NetworkWork = local2
		          = other.
		        this.m_StorageIo = local2
		          = other.
		        this.m_WebSocketIo = local2
		          = other.
		        this.m_P2PIo = local2
		          = other.
		        this.m_HttpRequestIo = local2
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeThreadAffinityInternal
	System.Void Dispose()


