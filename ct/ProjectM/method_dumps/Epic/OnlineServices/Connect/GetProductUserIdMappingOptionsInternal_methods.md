Type: GetProductUserIdMappingOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.GetProductUserIdMappingOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.GetProductUserIdMappingOptionsInternal
	System.Void set_AccountIdType(Epic.OnlineServices.ExternalAccountType value)
		this.m_AccountIdType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.GetProductUserIdMappingOptionsInternal
	System.Void set_TargetProductUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.GetProductUserIdMappingOptionsInternal
	System.Void Set(Epic.OnlineServices.Connect.GetProductUserIdMappingOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.ExternalAccountType AccountIdType = other.<AccountIdType>k__BackingField
		    this.m_AccountIdType = AccountIdType

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.GetProductUserIdMappingOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.GetProductUserIdMappingOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRelease()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryRelease()
		return


