Type: WindowsRTCOptionsPlatformSpecificOptions


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions
	System.String get_XAudio29DllPath()
		System.String XAudio29DllPath = this.<XAudio29DllPath>k__BackingField
		return XAudio29DllPath



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions
	System.Void set_XAudio29DllPath(System.String value)
		this.<XAudio29DllPath>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptionsInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<XAudio29DllPath>k__BackingField = local4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182728B69
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<XAudio29DllPath>k__BackingField = WindowsRTCOptionsPlatformSpecificOptionsInternal
		return

		INSN_182728B69:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions
	System.Void .ctor()

		base..ctor()
		return


