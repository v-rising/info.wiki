Type: AndroidInitializeOptionsSystemInitializeOptions


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions
	System.IntPtr get_Reserved()
		System.IntPtr Reserved = this.<Reserved>k__BackingField
		return Reserved



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions
	System.Void set_Reserved(System.IntPtr value)
		this.<Reserved>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions
	System.String get_OptionalInternalDirectory()
		System.String OptionalInternalDirectory = this.<OptionalInternalDirectory>k__BackingField
		return OptionalInternalDirectory



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions
	System.Void set_OptionalInternalDirectory(System.String value)
		this.<OptionalInternalDirectory>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions
	System.String get_OptionalExternalDirectory()
		System.String OptionalExternalDirectory = this.<OptionalExternalDirectory>k__BackingField
		return OptionalExternalDirectory



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions
	System.Void set_OptionalExternalDirectory(System.String value)
		this.<OptionalExternalDirectory>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptionsInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<OptionalInternalDirectory>k__BackingField = local5

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<OptionalExternalDirectory>k__BackingField = local10
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18492FFFD
            endif
		endif
        

		T value = .Value

		T value2 = .Value
		  = .
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<OptionalInternalDirectory>k__BackingField = AndroidInitializeOptionsSystemInitializeOptionsInternal

		T value3 = .Value
		  = .

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<OptionalExternalDirectory>k__BackingField = AndroidInitializeOptionsSystemInitializeOptionsInternal
		return

		INSN_18492FFFD:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AndroidInitializeOptionsSystemInitializeOptions
	System.Void .ctor()

		base..ctor()
		return


