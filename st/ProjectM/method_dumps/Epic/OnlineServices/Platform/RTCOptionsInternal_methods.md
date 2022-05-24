Type: RTCOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.RTCOptionsInternal
	System.IntPtr get_PlatformSpecificOptions()
		System.IntPtr m_PlatformSpecificOptions = this.m_PlatformSpecificOptions
		return m_PlatformSpecificOptions



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.RTCOptionsInternal
	System.Void set_PlatformSpecificOptions(System.IntPtr value)
		this.m_PlatformSpecificOptions = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.RTCOptionsInternal
	System.Void Set(Epic.OnlineServices.Platform.RTCOptions other)

		if (other != 0)
		    System.IntPtr PlatformSpecificOptions = other.<PlatformSpecificOptions>k__BackingField
		    this.m_PlatformSpecificOptions = PlatformSpecificOptions
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.RTCOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_PlatformSpecificOptions = other
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.RTCOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


