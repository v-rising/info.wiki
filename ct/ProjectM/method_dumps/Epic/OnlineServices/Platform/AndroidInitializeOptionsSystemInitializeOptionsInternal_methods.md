Type: AndroidInitializeOptionsSystemInitializeOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptionsInternal
	System.IntPtr get_Reserved()
		System.IntPtr m_Reserved = this.m_Reserved
		return m_Reserved



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptionsInternal
	System.Void set_Reserved(System.IntPtr value)
		this.m_Reserved = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptionsInternal
	System.String get_OptionalInternalDirectory()
		System.IntPtr m_OptionalInternalDirectory = this.m_OptionalInternalDirectory

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptionsInternal
	System.Void set_OptionalInternalDirectory(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptionsInternal
	System.String get_OptionalExternalDirectory()
		System.IntPtr m_OptionalExternalDirectory = this.m_OptionalExternalDirectory

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptionsInternal
	System.Void set_OptionalExternalDirectory(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptionsInternal
	System.Void Set(Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions other)

		if (other != 0)
		    System.IntPtr Reserved = other.<Reserved>k__BackingField
		    this.m_Reserved = Reserved

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


