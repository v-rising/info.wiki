Type: VerifyIdTokenOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenOptionsInternal
	System.Void set_IdToken(Epic.OnlineServices.Auth.IdToken value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Auth.IdTokenInternal, Epic.OnlineServices.Auth.IdToken>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenOptionsInternal
	System.Void Set(Epic.OnlineServices.Auth.VerifyIdTokenOptions other)

		if (other != 0)
		    Epic.OnlineServices.Auth.IdToken IdToken = other.<IdToken>k__BackingField

		    this.IdToken = IdToken
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_IdToken()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


