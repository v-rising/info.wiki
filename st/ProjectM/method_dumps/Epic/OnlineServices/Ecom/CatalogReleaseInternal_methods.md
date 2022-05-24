Type: CatalogReleaseInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogReleaseInternal
	System.String[] get_CompatibleAppIds()
		System.IntPtr m_CompatibleAppIds = this.m_CompatibleAppIds

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.String>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogReleaseInternal
	System.Void set_CompatibleAppIds(System.String[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.String>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogReleaseInternal
	System.String[] get_CompatiblePlatforms()
		System.IntPtr m_CompatiblePlatforms = this.m_CompatiblePlatforms

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.String>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogReleaseInternal
	System.Void set_CompatiblePlatforms(System.String[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.String>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogReleaseInternal
	System.String get_ReleaseNote()
		System.IntPtr m_ReleaseNote = this.m_ReleaseNote

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogReleaseInternal
	System.Void set_ReleaseNote(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogReleaseInternal
	System.Void Set(Epic.OnlineServices.Ecom.CatalogRelease other)

		if (other != 0)
		    System.String[] CompatibleAppIds = other.<CompatibleAppIds>k__BackingField

		    this.CompatibleAppIds = CompatibleAppIds
		    System.String[] CompatiblePlatforms = other.<CompatiblePlatforms>k__BackingField

		    this.CompatiblePlatforms = CompatiblePlatforms

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogReleaseInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogReleaseInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


