Type: CopyProductUserExternalAccountByAccountTypeOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.CopyProductUserExternalAccountByAccountTypeOptionsInternal
	System.Void set_TargetUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.CopyProductUserExternalAccountByAccountTypeOptionsInternal
	System.Void set_AccountIdType(Epic.OnlineServices.ExternalAccountType value)
		this.m_AccountIdType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.CopyProductUserExternalAccountByAccountTypeOptionsInternal
	System.Void Set(Epic.OnlineServices.Connect.CopyProductUserExternalAccountByAccountTypeOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.ExternalAccountType AccountIdType = other.<AccountIdType>k__BackingField
		    this.m_AccountIdType = AccountIdType
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.CopyProductUserExternalAccountByAccountTypeOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.CopyProductUserExternalAccountByAccountTypeOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


