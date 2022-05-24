Type: ExternalAccountInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfoInternal
	Epic.OnlineServices.ProductUserId get_ProductUserId()
		System.IntPtr m_ProductUserId = this.m_ProductUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfoInternal
	System.Void set_ProductUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfoInternal
	System.String get_DisplayName()
		System.IntPtr m_DisplayName = this.m_DisplayName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfoInternal
	System.Void set_DisplayName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfoInternal
	System.String get_AccountId()
		System.IntPtr m_AccountId = this.m_AccountId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfoInternal
	System.Void set_AccountId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfoInternal
	Epic.OnlineServices.ExternalAccountType get_AccountIdType()
		Epic.OnlineServices.ExternalAccountType m_AccountIdType = this.m_AccountIdType
		return m_AccountIdType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfoInternal
	System.Void set_AccountIdType(Epic.OnlineServices.ExternalAccountType value)
		this.m_AccountIdType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfoInternal
	System.Nullable`1<System.DateTimeOffset> get_LastLoginTime()
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.m_ApiVersion = local1
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfoInternal
	System.Void set_LastLoginTime(System.Nullable`1<System.DateTimeOffset> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfoInternal
	System.Void Set(Epic.OnlineServices.Connect.ExternalAccountInfo other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.ExternalAccountType AccountIdType = other.<AccountIdType>k__BackingField
		    this.m_AccountIdType = AccountIdType
		    System.Nullable`1<System.DateTimeOffset> LastLoginTime = other.<LastLoginTime>k__BackingField

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfoInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfoInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


