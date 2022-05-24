Type: CatalogItemInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.String get_CatalogNamespace()
		System.IntPtr m_CatalogNamespace = this.m_CatalogNamespace

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.Void set_CatalogNamespace(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.String get_Id()
		System.IntPtr m_Id = this.m_Id

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.Void set_Id(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.String get_EntitlementName()
		System.IntPtr m_EntitlementName = this.m_EntitlementName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.Void set_EntitlementName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.String get_TitleText()
		System.IntPtr m_TitleText = this.m_TitleText

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.Void set_TitleText(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.String get_DescriptionText()
		System.IntPtr m_DescriptionText = this.m_DescriptionText

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.Void set_DescriptionText(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.String get_LongDescriptionText()
		System.IntPtr m_LongDescriptionText = this.m_LongDescriptionText

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.Void set_LongDescriptionText(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.String get_TechnicalDetailsText()
		System.IntPtr m_TechnicalDetailsText = this.m_TechnicalDetailsText

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.Void set_TechnicalDetailsText(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.String get_DeveloperText()
		System.IntPtr m_DeveloperText = this.m_DeveloperText

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.Void set_DeveloperText(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	Epic.OnlineServices.Ecom.EcomItemType get_ItemType()
		Epic.OnlineServices.Ecom.EcomItemType m_ItemType = this.m_ItemType
		return m_ItemType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.Void set_ItemType(Epic.OnlineServices.Ecom.EcomItemType value)
		this.m_ItemType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.Int64 get_EntitlementEndTimestamp()
		System.Int64 m_EntitlementEndTimestamp = this.m_EntitlementEndTimestamp
		return m_EntitlementEndTimestamp



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.Void set_EntitlementEndTimestamp(System.Int64 value)
		this.m_EntitlementEndTimestamp = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.Void Set(Epic.OnlineServices.Ecom.CatalogItem other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean8 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Ecom.EcomItemType ItemType = other.<ItemType>k__BackingField
		    this.m_ItemType = ItemType
		    System.Int64 EntitlementEndTimestamp = other.<EntitlementEndTimestamp>k__BackingField
		    this.m_EntitlementEndTimestamp = EntitlementEndTimestamp
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CatalogItemInternal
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


