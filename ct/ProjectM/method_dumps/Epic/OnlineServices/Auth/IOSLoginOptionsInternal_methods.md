Type: IOSLoginOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSLoginOptionsInternal
	System.Void set_Credentials(Epic.OnlineServices.Auth.IOSCredentials value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Auth.IOSCredentialsInternal, Epic.OnlineServices.Auth.IOSCredentials>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSLoginOptionsInternal
	System.Void set_ScopeFlags(Epic.OnlineServices.Auth.AuthScopeFlags value)
		this.m_ScopeFlags = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSLoginOptionsInternal
	System.Void Set(Epic.OnlineServices.Auth.IOSLoginOptions other)

		if (other != 0)
		    Epic.OnlineServices.Auth.IOSCredentials Credentials = other.<Credentials>k__BackingField

		    this.Credentials = Credentials
		    Epic.OnlineServices.Auth.AuthScopeFlags ScopeFlags = other.<ScopeFlags>k__BackingField
		    this.m_ScopeFlags = ScopeFlags
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSLoginOptionsInternal
	System.Void Set(System.Object other)

		if (constant1 == 0)
		endif
        

		if (other == 0)
            goto INSN_18295C5E3
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local2 = 0

		if (other == 0)
            goto INSN_18295C5DE
        endif
		  = other.

		this.set_Credentials()
		  = other.
		this.m_ScopeFlags = local2

		INSN_18295C5DE:

		INSN_18295C5E3:
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.IOSLoginOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


