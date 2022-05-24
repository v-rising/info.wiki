Type: WindowsRTCOptions


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsRTCOptions
	Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions get_PlatformSpecificOptions()
		Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions PlatformSpecificOptions = this.<PlatformSpecificOptions>k__BackingField
		return PlatformSpecificOptions



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsRTCOptions
	System.Void set_PlatformSpecificOptions(Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions value)
		this.<PlatformSpecificOptions>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsRTCOptions
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Platform.WindowsRTCOptionsInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptionsInternal, Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions>()
		    this.<PlatformSpecificOptions>k__BackingField = local4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsRTCOptions
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184A70B1D
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptionsInternal, Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions>()
		this.<PlatformSpecificOptions>k__BackingField = WindowsRTCOptionsInternal
		return

		INSN_184A70B1D:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsRTCOptions
	System.Void .ctor()

		base..ctor()
		return


