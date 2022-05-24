Type: EntitlementInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EntitlementInternal
	System.String get_EntitlementName()
		System.IntPtr m_EntitlementName = this.m_EntitlementName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EntitlementInternal
	System.Void set_EntitlementName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EntitlementInternal
	System.String get_EntitlementId()
		System.IntPtr m_EntitlementId = this.m_EntitlementId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EntitlementInternal
	System.Void set_EntitlementId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EntitlementInternal
	System.String get_CatalogItemId()
		System.IntPtr m_CatalogItemId = this.m_CatalogItemId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EntitlementInternal
	System.Void set_CatalogItemId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EntitlementInternal
	System.Int32 get_ServerIndex()
		System.Int32 m_ServerIndex = this.m_ServerIndex
		return m_ServerIndex



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EntitlementInternal
	System.Void set_ServerIndex(System.Int32 value)
		this.m_ServerIndex = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EntitlementInternal
	System.Boolean get_Redeemed()
		System.Int32 m_Redeemed = this.m_Redeemed

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EntitlementInternal
	System.Void set_Redeemed(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EntitlementInternal
	System.Int64 get_EndTimestamp()
		System.Int64 m_EndTimestamp = this.m_EndTimestamp
		return m_EndTimestamp



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EntitlementInternal
	System.Void set_EndTimestamp(System.Int64 value)
		this.m_EndTimestamp = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EntitlementInternal
	System.Void Set(Epic.OnlineServices.Ecom.Entitlement other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Int32 ServerIndex = other.<ServerIndex>k__BackingField
		    this.m_ServerIndex = ServerIndex

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Int64 EndTimestamp = other.<EndTimestamp>k__BackingField
		    this.m_EndTimestamp = EndTimestamp
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EntitlementInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EntitlementInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


