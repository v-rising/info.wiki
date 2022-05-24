Type: KeyImageInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfoInternal
	System.String get_Type()
		System.IntPtr m_Type = this.m_Type

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfoInternal
	System.Void set_Type(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfoInternal
	System.String get_Url()
		System.IntPtr m_Url = this.m_Url

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfoInternal
	System.Void set_Url(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfoInternal
	System.UInt32 get_Width()
		System.UInt32 m_Width = this.m_Width
		return m_Width



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfoInternal
	System.Void set_Width(System.UInt32 value)
		this.m_Width = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfoInternal
	System.UInt32 get_Height()
		System.UInt32 m_Height = this.m_Height
		return m_Height



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfoInternal
	System.Void set_Height(System.UInt32 value)
		this.m_Height = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfoInternal
	System.Void Set(Epic.OnlineServices.Ecom.KeyImageInfo other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 Width = other.<Width>k__BackingField
		    this.m_Width = Width
		    System.UInt32 Height = other.<Height>k__BackingField
		    this.m_Height = Height
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfoInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.KeyImageInfoInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


