Type: CatalogRelease


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogRelease
	System.String[] get_CompatibleAppIds()
		System.String[] CompatibleAppIds = this.<CompatibleAppIds>k__BackingField
		return CompatibleAppIds



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogRelease
	System.Void set_CompatibleAppIds(System.String[] value)
		this.<CompatibleAppIds>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogRelease
	System.String[] get_CompatiblePlatforms()
		System.String[] CompatiblePlatforms = this.<CompatiblePlatforms>k__BackingField
		return CompatiblePlatforms



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogRelease
	System.Void set_CompatiblePlatforms(System.String[] value)
		this.<CompatiblePlatforms>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogRelease
	System.String get_ReleaseNote()
		System.String ReleaseNote = this.<ReleaseNote>k__BackingField
		return ReleaseNote



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogRelease
	System.Void set_ReleaseNote(System.String value)
		this.<ReleaseNote>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogRelease
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Ecom.CatalogReleaseInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.String>()
		    this.<CompatibleAppIds>k__BackingField = other

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<System.String>()
		    this.<CompatiblePlatforms>k__BackingField = other

		    T value3 = .Value

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ReleaseNote>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogRelease
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1823E0729
            endif
		endif
        

		this.Set()
		return

		INSN_1823E0729:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogRelease
	System.Void .ctor()

		base..ctor()
		return


