Type: ReportKeyEventOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.ReportKeyEventOptionsInternal
	System.Void set_PlatformSpecificInputData(System.IntPtr value)
		this.m_PlatformSpecificInputData = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.ReportKeyEventOptionsInternal
	System.Void Set(Epic.OnlineServices.UI.ReportKeyEventOptions other)

		if (other != 0)
		    System.IntPtr PlatformSpecificInputData = other.<PlatformSpecificInputData>k__BackingField
		    this.m_PlatformSpecificInputData = PlatformSpecificInputData
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.ReportKeyEventOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_PlatformSpecificInputData = other
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.ReportKeyEventOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


