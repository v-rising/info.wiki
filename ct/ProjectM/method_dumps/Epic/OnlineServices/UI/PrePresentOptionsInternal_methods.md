Type: PrePresentOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.PrePresentOptionsInternal
	System.Void set_PlatformSpecificData(System.IntPtr value)
		this.m_PlatformSpecificData = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.PrePresentOptionsInternal
	System.Void Set(Epic.OnlineServices.UI.PrePresentOptions other)

		if (other != 0)
		    System.IntPtr PlatformSpecificData = other.<PlatformSpecificData>k__BackingField
		    this.m_PlatformSpecificData = PlatformSpecificData
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.PrePresentOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_PlatformSpecificData = other
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.PrePresentOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


