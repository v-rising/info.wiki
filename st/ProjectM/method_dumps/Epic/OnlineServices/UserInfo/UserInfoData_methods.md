Type: UserInfoData


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoData
	Epic.OnlineServices.EpicAccountId get_UserId()
		Epic.OnlineServices.EpicAccountId UserId = this.<UserId>k__BackingField
		return UserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoData
	System.Void set_UserId(Epic.OnlineServices.EpicAccountId value)
		this.<UserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoData
	System.String get_Country()
		System.String Country = this.<Country>k__BackingField
		return Country



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoData
	System.Void set_Country(System.String value)
		this.<Country>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoData
	System.String get_DisplayName()
		System.String DisplayName = this.<DisplayName>k__BackingField
		return DisplayName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoData
	System.Void set_DisplayName(System.String value)
		this.<DisplayName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoData
	System.String get_PreferredLanguage()
		System.String PreferredLanguage = this.<PreferredLanguage>k__BackingField
		return PreferredLanguage



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoData
	System.Void set_PreferredLanguage(System.String value)
		this.<PreferredLanguage>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoData
	System.String get_Nickname()
		System.String Nickname = this.<Nickname>k__BackingField
		return Nickname



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoData
	System.Void set_Nickname(System.String value)
		this.<Nickname>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoData
	System.Void Set(System.Nullable`1<Epic.OnlineServices.UserInfo.UserInfoDataInternal> other)

		if ( != 0)

		    T value = .Value
		      = .
		      = .
		    ulong local3 = 0

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<UserId>k__BackingField = other

		    T value2 = .Value
		      = .
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Country>k__BackingField = other

		    T value3 = .Value
		      = .
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<DisplayName>k__BackingField = other

		    T value4 = .Value
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<PreferredLanguage>k__BackingField = other

		    T value5 = .Value
		      = .

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Nickname>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoData
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184A88D23
            endif
		endif
        

		this.Set()
		return

		INSN_184A88D23:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoData
	System.Void .ctor()

		base..ctor()
		return


