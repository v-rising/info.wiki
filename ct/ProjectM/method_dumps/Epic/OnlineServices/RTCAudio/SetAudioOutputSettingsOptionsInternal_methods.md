Type: SetAudioOutputSettingsOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.SetAudioOutputSettingsOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.SetAudioOutputSettingsOptionsInternal
	System.Void set_DeviceId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.SetAudioOutputSettingsOptionsInternal
	System.Void set_Volume(System.Single value)
		this.m_Volume = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.SetAudioOutputSettingsOptionsInternal
	System.Void Set(Epic.OnlineServices.RTCAudio.SetAudioOutputSettingsOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Single Volume = other.<Volume>k__BackingField
		    this.m_Volume = Volume
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.SetAudioOutputSettingsOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.SetAudioOutputSettingsOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


