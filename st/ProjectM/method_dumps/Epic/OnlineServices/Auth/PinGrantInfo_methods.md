Type: PinGrantInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfo
	System.String get_UserCode()
		System.String UserCode = this.<UserCode>k__BackingField
		return UserCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfo
	System.Void set_UserCode(System.String value)
		this.<UserCode>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfo
	System.String get_VerificationURI()
		System.String VerificationURI = this.<VerificationURI>k__BackingField
		return VerificationURI



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfo
	System.Void set_VerificationURI(System.String value)
		this.<VerificationURI>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfo
	System.Int32 get_ExpiresIn()
		System.Int32 ExpiresIn = this.<ExpiresIn>k__BackingField
		return ExpiresIn



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfo
	System.Void set_ExpiresIn(System.Int32 value)
		this.<ExpiresIn>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfo
	System.String get_VerificationURIComplete()
		System.String VerificationURIComplete = this.<VerificationURIComplete>k__BackingField
		return VerificationURIComplete



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfo
	System.Void set_VerificationURIComplete(System.String value)
		this.<VerificationURIComplete>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Auth.PinGrantInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<UserCode>k__BackingField = other

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<VerificationURI>k__BackingField = other

		    T value3 = .Value
		      = .

		    T value4 = .Value

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<VerificationURIComplete>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184A4A4B9
            endif
		endif
        

		this.Set()
		return

		INSN_184A4A4B9:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.PinGrantInfo
	System.Void .ctor()

		base..ctor()
		return


