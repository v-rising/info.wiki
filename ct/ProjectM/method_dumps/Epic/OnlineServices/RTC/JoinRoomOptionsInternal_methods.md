Type: JoinRoomOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.JoinRoomOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.JoinRoomOptionsInternal
	System.Void set_RoomName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.JoinRoomOptionsInternal
	System.Void set_ClientBaseUrl(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.JoinRoomOptionsInternal
	System.Void set_ParticipantToken(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.JoinRoomOptionsInternal
	System.Void set_ParticipantId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.JoinRoomOptionsInternal
	System.Void set_Flags(Epic.OnlineServices.RTC.JoinRoomFlags value)
		this.m_Flags = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.JoinRoomOptionsInternal
	System.Void set_ManualAudioInputEnabled(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.JoinRoomOptionsInternal
	System.Void set_ManualAudioOutputEnabled(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.JoinRoomOptionsInternal
	System.Void Set(Epic.OnlineServices.RTC.JoinRoomOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.RTC.JoinRoomFlags Flags = other.<Flags>k__BackingField
		    this.m_Flags = Flags

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalSet()
		    local18 = local21

		    System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.JoinRoomOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.JoinRoomOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


