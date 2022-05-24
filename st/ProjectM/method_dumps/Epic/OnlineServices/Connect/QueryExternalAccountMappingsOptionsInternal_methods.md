Type: QueryExternalAccountMappingsOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.QueryExternalAccountMappingsOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.QueryExternalAccountMappingsOptionsInternal
	System.Void set_AccountIdType(Epic.OnlineServices.ExternalAccountType value)
		this.m_AccountIdType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.QueryExternalAccountMappingsOptionsInternal
	System.Void set_ExternalAccountIds(System.String[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.String>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.QueryExternalAccountMappingsOptionsInternal
	System.Void Set(Epic.OnlineServices.Connect.QueryExternalAccountMappingsOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.ExternalAccountType AccountIdType = other.<AccountIdType>k__BackingField
		    this.m_AccountIdType = AccountIdType
		    System.String[] ExternalAccountIds = other.<ExternalAccountIds>k__BackingField

		    this.ExternalAccountIds = ExternalAccountIds
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.QueryExternalAccountMappingsOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.QueryExternalAccountMappingsOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


