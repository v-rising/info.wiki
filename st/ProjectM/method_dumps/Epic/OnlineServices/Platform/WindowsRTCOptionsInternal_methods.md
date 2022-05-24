Type: WindowsRTCOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsRTCOptionsInternal
	Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions get_PlatformSpecificOptions()
		System.IntPtr m_PlatformSpecificOptions = this.m_PlatformSpecificOptions

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptionsInternal, Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsRTCOptionsInternal
	System.Void set_PlatformSpecificOptions(Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptionsInternal, Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsRTCOptionsInternal
	System.Void Set(Epic.OnlineServices.Platform.WindowsRTCOptions other)

		if (other != 0)
		    Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions PlatformSpecificOptions = other.<PlatformSpecificOptions>k__BackingField

		    this.PlatformSpecificOptions = PlatformSpecificOptions
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsRTCOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_PlatformSpecificOptions()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsRTCOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


