Type: ExternalAccountInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfo
	Epic.OnlineServices.ProductUserId get_ProductUserId()
		Epic.OnlineServices.ProductUserId ProductUserId = this.<ProductUserId>k__BackingField
		return ProductUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfo
	System.Void set_ProductUserId(Epic.OnlineServices.ProductUserId value)
		this.<ProductUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfo
	System.String get_DisplayName()
		System.String DisplayName = this.<DisplayName>k__BackingField
		return DisplayName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfo
	System.Void set_DisplayName(System.String value)
		this.<DisplayName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfo
	System.String get_AccountId()
		System.String AccountId = this.<AccountId>k__BackingField
		return AccountId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfo
	System.Void set_AccountId(System.String value)
		this.<AccountId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfo
	Epic.OnlineServices.ExternalAccountType get_AccountIdType()
		Epic.OnlineServices.ExternalAccountType AccountIdType = this.<AccountIdType>k__BackingField
		return AccountIdType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfo
	System.Void set_AccountIdType(Epic.OnlineServices.ExternalAccountType value)
		this.<AccountIdType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfo
	System.Nullable`1<System.DateTimeOffset> get_LastLoginTime()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfo
	System.Void set_LastLoginTime(System.Nullable`1<System.DateTimeOffset> value)
		this.<LastLoginTime>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Connect.ExternalAccountInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<ProductUserId>k__BackingField = other

		    T value2 = .Value
		      = .
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<DisplayName>k__BackingField = other

		    T value3 = .Value
		      = .
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<AccountId>k__BackingField = other

		    T value4 = .Value
		      = .

		    T value5 = .Value
		      = .
		    ulong local12 = 0

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<LastLoginTime>k__BackingField = constant9
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18225C323
            endif
		endif
        

		this.Set()
		return

		INSN_18225C323:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ExternalAccountInfo
	System.Void .ctor()

		base..ctor()
		return


