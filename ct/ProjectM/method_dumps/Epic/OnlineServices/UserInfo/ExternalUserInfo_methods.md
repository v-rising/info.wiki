Type: ExternalUserInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfo
	Epic.OnlineServices.ExternalAccountType get_AccountType()
		Epic.OnlineServices.ExternalAccountType AccountType = this.<AccountType>k__BackingField
		return AccountType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfo
	System.Void set_AccountType(Epic.OnlineServices.ExternalAccountType value)
		this.<AccountType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfo
	System.String get_AccountId()
		System.String AccountId = this.<AccountId>k__BackingField
		return AccountId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfo
	System.Void set_AccountId(System.String value)
		this.<AccountId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfo
	System.String get_DisplayName()
		System.String DisplayName = this.<DisplayName>k__BackingField
		return DisplayName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfo
	System.Void set_DisplayName(System.String value)
		this.<DisplayName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.UserInfo.ExternalUserInfoInternal> other)

		if ( != 0)

		    T value = .Value
		    this.<AccountType>k__BackingField = constant9

		    T value2 = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<AccountId>k__BackingField = local5

		    T value3 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<DisplayName>k__BackingField = local9
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18225D080
            endif
		endif
        

		T value = .Value
		this.<AccountType>k__BackingField = constant19

		T value2 = .Value
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<AccountId>k__BackingField = ExternalUserInfoInternal

		T value3 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<DisplayName>k__BackingField = ExternalUserInfoInternal
		return

		INSN_18225D080:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.ExternalUserInfo
	System.Void .ctor()

		base..ctor()
		return


