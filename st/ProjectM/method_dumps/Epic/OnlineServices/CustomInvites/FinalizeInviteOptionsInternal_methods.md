Type: FinalizeInviteOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.FinalizeInviteOptionsInternal
	System.Void set_TargetUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.FinalizeInviteOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.FinalizeInviteOptionsInternal
	System.Void set_CustomInviteId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.FinalizeInviteOptionsInternal
	System.Void set_ProcessingResult(Epic.OnlineServices.Result value)
		this.m_ProcessingResult = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.FinalizeInviteOptionsInternal
	System.Void Set(Epic.OnlineServices.CustomInvites.FinalizeInviteOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Result ProcessingResult = other.<ProcessingResult>k__BackingField
		    this.m_ProcessingResult = ProcessingResult
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.FinalizeInviteOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.FinalizeInviteOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


