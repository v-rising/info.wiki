Type: UserLoginInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.UserLoginInfo
	System.String get_DisplayName()
		System.String DisplayName = this.<DisplayName>k__BackingField
		return DisplayName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.UserLoginInfo
	System.Void set_DisplayName(System.String value)
		this.<DisplayName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.UserLoginInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Connect.UserLoginInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<DisplayName>k__BackingField = local4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.UserLoginInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1826DB639
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<DisplayName>k__BackingField = UserLoginInfoInternal
		return

		INSN_1826DB639:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.UserLoginInfo
	System.Void .ctor()

		base..ctor()
		return


