Type: SendCustomInviteOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteOptionsInternal
	System.Void set_TargetUserIds(Epic.OnlineServices.ProductUserId[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.ProductUserId>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteOptionsInternal
	System.Void Set(Epic.OnlineServices.CustomInvites.SendCustomInviteOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.ProductUserId[] TargetUserIds = other.<TargetUserIds>k__BackingField

		    this.TargetUserIds = TargetUserIds
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.SendCustomInviteOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


