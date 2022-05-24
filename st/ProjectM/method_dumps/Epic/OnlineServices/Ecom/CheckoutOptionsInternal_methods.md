Type: CheckoutOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutOptionsInternal
	System.Void set_OverrideCatalogNamespace(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutOptionsInternal
	System.Void set_Entries(Epic.OnlineServices.Ecom.CheckoutEntry[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.CheckoutEntryInternal, Epic.OnlineServices.Ecom.CheckoutEntry>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutOptionsInternal
	System.Void Set(Epic.OnlineServices.Ecom.CheckoutOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Ecom.CheckoutEntry[] Entries = other.<Entries>k__BackingField

		    this.Entries = Entries
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


