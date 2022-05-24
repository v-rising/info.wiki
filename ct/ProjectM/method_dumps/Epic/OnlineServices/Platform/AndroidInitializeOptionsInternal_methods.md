Type: AndroidInitializeOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsInternal
	System.Void set_AllocateMemoryFunction(System.IntPtr value)
		this.m_AllocateMemoryFunction = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsInternal
	System.Void set_ReallocateMemoryFunction(System.IntPtr value)
		this.m_ReallocateMemoryFunction = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsInternal
	System.Void set_ReleaseMemoryFunction(System.IntPtr value)
		this.m_ReleaseMemoryFunction = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsInternal
	System.Void set_ProductName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsInternal
	System.Void set_ProductVersion(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsInternal
	System.Void set_Reserved(System.IntPtr value)
		this.m_Reserved = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsInternal
	System.Void set_SystemInitializeOptions(Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptionsInternal, Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsInternal
	System.Void set_OverrideThreadAffinity(Epic.OnlineServices.Platform.InitializeThreadAffinity value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Platform.InitializeThreadAffinityInternal, Epic.OnlineServices.Platform.InitializeThreadAffinity>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsInternal
	System.Void Set(Epic.OnlineServices.Platform.AndroidInitializeOptions other)

		if (other != 0)
		    System.IntPtr AllocateMemoryFunction = other.<AllocateMemoryFunction>k__BackingField
		    this.m_AllocateMemoryFunction = AllocateMemoryFunction
		    System.IntPtr ReallocateMemoryFunction = other.<ReallocateMemoryFunction>k__BackingField
		    this.m_ReallocateMemoryFunction = ReallocateMemoryFunction
		    System.IntPtr ReleaseMemoryFunction = other.<ReleaseMemoryFunction>k__BackingField
		    this.m_ReleaseMemoryFunction = ReleaseMemoryFunction

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.IntPtr Reserved = other.<Reserved>k__BackingField
		    this.m_Reserved = Reserved
		    Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions SystemInitializeOptions = other.<SystemInitializeOptions>k__BackingField

		    this.SystemInitializeOptions = SystemInitializeOptions
		    Epic.OnlineServices.Platform.InitializeThreadAffinity OverrideThreadAffinity = other.<OverrideThreadAffinity>k__BackingField

		    this.OverrideThreadAffinity = OverrideThreadAffinity
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean8 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


