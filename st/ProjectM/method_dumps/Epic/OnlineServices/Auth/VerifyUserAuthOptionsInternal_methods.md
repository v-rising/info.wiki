Type: VerifyUserAuthOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyUserAuthOptionsInternal
	System.Void set_AuthToken(Epic.OnlineServices.Auth.Token value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Auth.TokenInternal, Epic.OnlineServices.Auth.Token>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyUserAuthOptionsInternal
	System.Void Set(Epic.OnlineServices.Auth.VerifyUserAuthOptions other)

		if (other != 0)
		    Epic.OnlineServices.Auth.Token AuthToken = other.<AuthToken>k__BackingField

		    this.AuthToken = AuthToken
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyUserAuthOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_AuthToken()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyUserAuthOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


