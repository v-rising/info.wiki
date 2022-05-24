Type: EndPlayerSessionOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsInternal
	System.Void set_AccountId(Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountIdInternal>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsInternal
	System.Void Set(Epic.OnlineServices.Metrics.EndPlayerSessionOptions other)

		if (other != 0)
		    Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId AccountId = other.<AccountId>k__BackingField

		    this.AccountId = AccountId
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_AccountId()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose<Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountIdInternal>()
		return


