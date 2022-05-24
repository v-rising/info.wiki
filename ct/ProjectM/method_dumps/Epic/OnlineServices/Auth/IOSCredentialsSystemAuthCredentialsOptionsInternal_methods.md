Type: IOSCredentialsSystemAuthCredentialsOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptionsInternal
	System.IntPtr get_PresentationContextProviding()
		System.IntPtr m_PresentationContextProviding = this.m_PresentationContextProviding
		return m_PresentationContextProviding



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptionsInternal
	System.Void set_PresentationContextProviding(System.IntPtr value)
		this.m_PresentationContextProviding = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptionsInternal
	System.Void Set(Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptions other)

		if (other != 0)
		    System.IntPtr PresentationContextProviding = other.<PresentationContextProviding>k__BackingField
		    this.m_PresentationContextProviding = PresentationContextProviding
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_PresentationContextProviding = other
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


