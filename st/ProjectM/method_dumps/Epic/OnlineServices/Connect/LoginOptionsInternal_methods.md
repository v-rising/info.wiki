Type: LoginOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginOptionsInternal
	System.Void set_Credentials(Epic.OnlineServices.Connect.Credentials value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.CredentialsInternal, Epic.OnlineServices.Connect.Credentials>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginOptionsInternal
	System.Void set_UserLoginInfo(Epic.OnlineServices.Connect.UserLoginInfo value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.UserLoginInfoInternal, Epic.OnlineServices.Connect.UserLoginInfo>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginOptionsInternal
	System.Void Set(Epic.OnlineServices.Connect.LoginOptions other)

		if (other != 0)
		    Epic.OnlineServices.Connect.Credentials Credentials = other.<Credentials>k__BackingField

		    this.Credentials = Credentials
		    Epic.OnlineServices.Connect.UserLoginInfo UserLoginInfo = other.<UserLoginInfo>k__BackingField

		    this.UserLoginInfo = UserLoginInfo
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_Credentials()
		          = other.

		        this.set_UserLoginInfo()
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


