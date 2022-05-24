Type: VerifyIdTokenOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenOptionsInternal
	System.Void set_IdToken(Epic.OnlineServices.Connect.IdToken value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.IdTokenInternal, Epic.OnlineServices.Connect.IdToken>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenOptionsInternal
	System.Void Set(Epic.OnlineServices.Connect.VerifyIdTokenOptions other)

		if (other != 0)
		    Epic.OnlineServices.Connect.IdToken IdToken = other.<IdToken>k__BackingField

		    this.IdToken = IdToken
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenOptionsInternal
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

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


