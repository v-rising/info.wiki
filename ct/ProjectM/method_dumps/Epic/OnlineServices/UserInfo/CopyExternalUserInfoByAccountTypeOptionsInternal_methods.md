Type: CopyExternalUserInfoByAccountTypeOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.CopyExternalUserInfoByAccountTypeOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.CopyExternalUserInfoByAccountTypeOptionsInternal
	System.Void set_TargetUserId(Epic.OnlineServices.EpicAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.CopyExternalUserInfoByAccountTypeOptionsInternal
	System.Void set_AccountType(Epic.OnlineServices.ExternalAccountType value)
		this.m_AccountType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.CopyExternalUserInfoByAccountTypeOptionsInternal
	System.Void Set(Epic.OnlineServices.UserInfo.CopyExternalUserInfoByAccountTypeOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.ExternalAccountType AccountType = other.<AccountType>k__BackingField
		    this.m_AccountType = AccountType
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.CopyExternalUserInfoByAccountTypeOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.CopyExternalUserInfoByAccountTypeOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


