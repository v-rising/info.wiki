Type: SendAudioOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.SendAudioOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.SendAudioOptionsInternal
	System.Void set_RoomName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.SendAudioOptionsInternal
	System.Void set_Buffer(Epic.OnlineServices.RTCAudio.AudioBuffer value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.AudioBufferInternal, Epic.OnlineServices.RTCAudio.AudioBuffer>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.SendAudioOptionsInternal
	System.Void Set(Epic.OnlineServices.RTCAudio.SendAudioOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.RTCAudio.AudioBuffer Buffer = other.<Buffer>k__BackingField

		    this.Buffer = Buffer
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.SendAudioOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.SendAudioOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


