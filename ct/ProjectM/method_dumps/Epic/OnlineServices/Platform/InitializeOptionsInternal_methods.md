Type: InitializeOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeOptionsInternal
	System.Void set_AllocateMemoryFunction(System.IntPtr value)
		this.m_AllocateMemoryFunction = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeOptionsInternal
	System.Void set_ReallocateMemoryFunction(System.IntPtr value)
		this.m_ReallocateMemoryFunction = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeOptionsInternal
	System.Void set_ReleaseMemoryFunction(System.IntPtr value)
		this.m_ReleaseMemoryFunction = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeOptionsInternal
	System.Void set_ProductName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeOptionsInternal
	System.Void set_ProductVersion(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeOptionsInternal
	System.Void set_SystemInitializeOptions(System.IntPtr value)
		this.m_SystemInitializeOptions = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeOptionsInternal
	System.Void set_OverrideThreadAffinity(Epic.OnlineServices.Platform.InitializeThreadAffinity value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Platform.InitializeThreadAffinityInternal, Epic.OnlineServices.Platform.InitializeThreadAffinity>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeOptionsInternal
	System.Void Set(Epic.OnlineServices.Platform.InitializeOptions other)

		if (other != 0)
		    System.IntPtr AllocateMemoryFunction = other.<AllocateMemoryFunction>k__BackingField
		    this.m_AllocateMemoryFunction = AllocateMemoryFunction
		    System.IntPtr ReallocateMemoryFunction = other.<ReallocateMemoryFunction>k__BackingField
		    this.m_ReallocateMemoryFunction = ReallocateMemoryFunction
		    System.IntPtr ReleaseMemoryFunction = other.<ReleaseMemoryFunction>k__BackingField
		    this.m_ReleaseMemoryFunction = ReleaseMemoryFunction

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Int32[] local12 = new System.Int32[2]
		    local12[0] = 1
		    local12[0] = 1

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet<System.Int32>()
		    this.m_Reserved = local2
		    System.IntPtr SystemInitializeOptions = other.<SystemInitializeOptions>k__BackingField
		    this.m_SystemInitializeOptions = SystemInitializeOptions
		    Epic.OnlineServices.Platform.InitializeThreadAffinity OverrideThreadAffinity = other.<OverrideThreadAffinity>k__BackingField

		    this.OverrideThreadAffinity = OverrideThreadAffinity
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeOptionsInternal
	System.Void Set(System.Object other)

		if (constant1 == 0)
		endif
        

		if (other != 0)
            goto INSN_1829647A5
        endif

		INSN_1829647A5:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local3 = 0

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.InitializeOptionsInternal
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


