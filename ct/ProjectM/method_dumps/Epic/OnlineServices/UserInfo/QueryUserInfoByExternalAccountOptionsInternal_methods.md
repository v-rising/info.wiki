Type: QueryUserInfoByExternalAccountOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountOptionsInternal
	System.Void set_ExternalAccountId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountOptionsInternal
	System.Void set_AccountType(Epic.OnlineServices.ExternalAccountType value)
		this.m_AccountType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountOptionsInternal
	System.Void Set(Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountOptions other)

		if (other != 0)

		    if (constant2 == 0)
		    endif
            

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.ExternalAccountType AccountType = other.<AccountType>k__BackingField
		    this.m_AccountType = AccountType
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


