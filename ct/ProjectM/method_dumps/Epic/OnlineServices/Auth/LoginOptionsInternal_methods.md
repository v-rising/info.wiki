Type: LoginOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginOptionsInternal
	System.Void set_Credentials(Epic.OnlineServices.Auth.Credentials value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Auth.CredentialsInternal, Epic.OnlineServices.Auth.Credentials>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginOptionsInternal
	System.Void set_ScopeFlags(Epic.OnlineServices.Auth.AuthScopeFlags value)
		this.m_ScopeFlags = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginOptionsInternal
	System.Void Set(Epic.OnlineServices.Auth.LoginOptions other)

		if (other != 0)
		    Epic.OnlineServices.Auth.Credentials Credentials = other.<Credentials>k__BackingField

		    this.Credentials = Credentials
		    Epic.OnlineServices.Auth.AuthScopeFlags ScopeFlags = other.<ScopeFlags>k__BackingField
		    this.m_ScopeFlags = ScopeFlags
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_Credentials()
		          = other.
		        this.m_ScopeFlags = local2
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


