Type: PinGrantInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfoInternal
	System.String get_UserCode()
		System.IntPtr m_UserCode = this.m_UserCode

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfoInternal
	System.Void set_UserCode(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfoInternal
	System.String get_VerificationURI()
		System.IntPtr m_VerificationURI = this.m_VerificationURI

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfoInternal
	System.Void set_VerificationURI(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfoInternal
	System.Int32 get_ExpiresIn()
		System.Int32 m_ExpiresIn = this.m_ExpiresIn
		return m_ExpiresIn



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfoInternal
	System.Void set_ExpiresIn(System.Int32 value)
		this.m_ExpiresIn = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfoInternal
	System.String get_VerificationURIComplete()
		System.IntPtr m_VerificationURIComplete = this.m_VerificationURIComplete

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfoInternal
	System.Void set_VerificationURIComplete(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfoInternal
	System.Void Set(Epic.OnlineServices.Auth.PinGrantInfo other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Int32 ExpiresIn = other.<ExpiresIn>k__BackingField
		    this.m_ExpiresIn = ExpiresIn

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfoInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfoInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


