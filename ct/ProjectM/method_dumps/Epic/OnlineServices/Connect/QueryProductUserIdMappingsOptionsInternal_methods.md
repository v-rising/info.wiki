Type: QueryProductUserIdMappingsOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.QueryProductUserIdMappingsOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.QueryProductUserIdMappingsOptionsInternal
	System.Void set_AccountIdType_DEPRECATED(Epic.OnlineServices.ExternalAccountType value)
		this.m_AccountIdType_DEPRECATED = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.QueryProductUserIdMappingsOptionsInternal
	System.Void set_ProductUserIds(Epic.OnlineServices.ProductUserId[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.ProductUserId>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.QueryProductUserIdMappingsOptionsInternal
	System.Void Set(Epic.OnlineServices.Connect.QueryProductUserIdMappingsOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.ExternalAccountType AccountIdType_DEPRECATED = other.<AccountIdType_DEPRECATED>k__BackingField
		    this.m_AccountIdType_DEPRECATED = AccountIdType_DEPRECATED
		    Epic.OnlineServices.ProductUserId[] ProductUserIds = other.<ProductUserIds>k__BackingField

		    this.ProductUserIds = ProductUserIds
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.QueryProductUserIdMappingsOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.QueryProductUserIdMappingsOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


