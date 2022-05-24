Type: AccountFeatureRestrictedInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo
	System.String get_VerificationURI()
		System.String VerificationURI = this.<VerificationURI>k__BackingField
		return VerificationURI



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo
	System.Void set_VerificationURI(System.String value)
		this.<VerificationURI>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Auth.AccountFeatureRestrictedInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<VerificationURI>k__BackingField = local4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1822E4CC9
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<VerificationURI>k__BackingField = AccountFeatureRestrictedInfoInternal
		return

		INSN_1822E4CC9:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo
	System.Void .ctor()

		base..ctor()
		return


