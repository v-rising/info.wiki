Type: RedeemEntitlementsOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.RedeemEntitlementsOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.RedeemEntitlementsOptionsInternal
	System.Void set_EntitlementIds(System.String[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.String>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.RedeemEntitlementsOptionsInternal
	System.Void Set(Epic.OnlineServices.Ecom.RedeemEntitlementsOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.String[] EntitlementIds = other.<EntitlementIds>k__BackingField

		    this.EntitlementIds = EntitlementIds
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.RedeemEntitlementsOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.RedeemEntitlementsOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


