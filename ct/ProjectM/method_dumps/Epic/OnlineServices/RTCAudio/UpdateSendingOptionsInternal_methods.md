Type: UpdateSendingOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingOptionsInternal
	System.Void set_RoomName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingOptionsInternal
	System.Void set_AudioStatus(Epic.OnlineServices.RTCAudio.RTCAudioStatus value)
		this.m_AudioStatus = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingOptionsInternal
	System.Void Set(Epic.OnlineServices.RTCAudio.UpdateSendingOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.RTCAudio.RTCAudioStatus AudioStatus = other.<AudioStatus>k__BackingField
		    this.m_AudioStatus = AudioStatus
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


