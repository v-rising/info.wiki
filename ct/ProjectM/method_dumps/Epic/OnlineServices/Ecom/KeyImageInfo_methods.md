Type: KeyImageInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfo
	System.String get_Type()
		System.String Type = this.<Type>k__BackingField
		return Type



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfo
	System.Void set_Type(System.String value)
		this.<Type>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfo
	System.String get_Url()
		System.String Url = this.<Url>k__BackingField
		return Url



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfo
	System.Void set_Url(System.String value)
		this.<Url>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfo
	System.UInt32 get_Width()
		System.UInt32 Width = this.<Width>k__BackingField
		return Width



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfo
	System.Void set_Width(System.UInt32 value)
		this.<Width>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfo
	System.UInt32 get_Height()
		System.UInt32 Height = this.<Height>k__BackingField
		return Height



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfo
	System.Void set_Height(System.UInt32 value)
		this.<Height>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Ecom.KeyImageInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Type>k__BackingField = local4

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Url>k__BackingField = local8

		    T value3 = .Value
		      = .

		    T value4 = .Value
		      = .
		    this.<Height>k__BackingField = value4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18243E110
            endif
		endif
        

		T value = .Value
		  = .
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Type>k__BackingField = KeyImageInfoInternal

		T value2 = .Value
		  = .

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Url>k__BackingField = KeyImageInfoInternal

		T value3 = .Value
		  = .

		T value4 = .Value
		  = .
		this.<Height>k__BackingField = value4
		return

		INSN_18243E110:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfo
	System.Void .ctor()

		base..ctor()
		return


