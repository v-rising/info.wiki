Type: WindowsOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void set_Reserved(System.IntPtr value)
		this.m_Reserved = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void set_ProductId(System.String value)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void set_SandboxId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void set_ClientCredentials(Epic.OnlineServices.Platform.ClientCredentials value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Platform.ClientCredentialsInternal>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void set_IsServer(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void set_EncryptionKey(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void set_OverrideCountryCode(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void set_OverrideLocaleCode(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void set_DeploymentId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void set_Flags(Epic.OnlineServices.Platform.PlatformFlags value)
		this.m_Flags = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void set_CacheDirectory(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void set_TickBudgetInMilliseconds(System.UInt32 value)
		this.m_TickBudgetInMilliseconds = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void set_RTCOptions(Epic.OnlineServices.Platform.WindowsRTCOptions value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Platform.WindowsRTCOptionsInternal, Epic.OnlineServices.Platform.WindowsRTCOptions>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void Set(Epic.OnlineServices.Platform.WindowsOptions other)

		if (other != 0)
		    System.IntPtr Reserved = other.<Reserved>k__BackingField
		    this.m_Reserved = Reserved

		    if (constant2 == 0)
		    endif
            

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Platform.ClientCredentials ClientCredentials = other.<ClientCredentials>k__BackingField

		    this.ClientCredentials = ClientCredentials

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Platform.PlatformFlags Flags = other.<Flags>k__BackingField
		    this.m_Flags = Flags

		    System.Boolean boolean8 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 TickBudgetInMilliseconds = other.<TickBudgetInMilliseconds>k__BackingField
		    this.m_TickBudgetInMilliseconds = TickBudgetInMilliseconds
		    Epic.OnlineServices.Platform.WindowsRTCOptions RTCOptions = other.<RTCOptions>k__BackingField

		    this.RTCOptions = RTCOptions
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose<Epic.OnlineServices.Platform.ClientCredentialsInternal>()

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean8 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean9 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean10 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


