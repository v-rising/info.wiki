Type: ModInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModInfoInternal
	Epic.OnlineServices.Mods.ModIdentifier[] get_Mods()
		System.IntPtr m_Mods = this.m_Mods

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Mods.ModIdentifierInternal, Epic.OnlineServices.Mods.ModIdentifier>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModInfoInternal
	System.Void set_Mods(Epic.OnlineServices.Mods.ModIdentifier[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Mods.ModIdentifierInternal, Epic.OnlineServices.Mods.ModIdentifier>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModInfoInternal
	Epic.OnlineServices.Mods.ModEnumerationType get_Type()
		Epic.OnlineServices.Mods.ModEnumerationType m_Type = this.m_Type
		return m_Type



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModInfoInternal
	System.Void set_Type(Epic.OnlineServices.Mods.ModEnumerationType value)
		this.m_Type = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModInfoInternal
	System.Void Set(Epic.OnlineServices.Mods.ModInfo other)

		if (other != 0)
		    Epic.OnlineServices.Mods.ModIdentifier[] Mods = other.<Mods>k__BackingField

		    this.Mods = Mods
		    Epic.OnlineServices.Mods.ModEnumerationType Type = other.<Type>k__BackingField
		    this.m_Type = Type
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModInfoInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_Mods()
		          = other.
		        this.m_Type = local2
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModInfoInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


