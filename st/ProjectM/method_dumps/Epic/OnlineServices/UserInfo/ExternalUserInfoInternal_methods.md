Type: ExternalUserInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfoInternal
	Epic.OnlineServices.ExternalAccountType get_AccountType()
		Epic.OnlineServices.ExternalAccountType m_AccountType = this.m_AccountType
		return m_AccountType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfoInternal
	System.Void set_AccountType(Epic.OnlineServices.ExternalAccountType value)
		this.m_AccountType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfoInternal
	System.String get_AccountId()
		System.IntPtr m_AccountId = this.m_AccountId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfoInternal
	System.Void set_AccountId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfoInternal
	System.String get_DisplayName()
		System.IntPtr m_DisplayName = this.m_DisplayName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfoInternal
	System.Void set_DisplayName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfoInternal
	System.Void Set(Epic.OnlineServices.UserInfo.ExternalUserInfo other)

		if (other != 0)
		    Epic.OnlineServices.ExternalAccountType AccountType = other.<AccountType>k__BackingField
		    this.m_AccountType = AccountType

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfoInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfoInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


