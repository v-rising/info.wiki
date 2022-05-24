Type: QueryOwnershipTokenOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipTokenOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipTokenOptionsInternal
	System.Void set_CatalogItemIds(System.String[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.String>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipTokenOptionsInternal
	System.Void set_CatalogNamespace(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipTokenOptionsInternal
	System.Void Set(Epic.OnlineServices.Ecom.QueryOwnershipTokenOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.String[] CatalogItemIds = other.<CatalogItemIds>k__BackingField

		    this.CatalogItemIds = CatalogItemIds

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipTokenOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipTokenOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


