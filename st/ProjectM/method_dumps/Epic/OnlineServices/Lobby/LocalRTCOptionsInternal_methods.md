Type: LocalRTCOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptionsInternal
	System.UInt32 get_Flags()
		System.UInt32 m_Flags = this.m_Flags
		return m_Flags



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptionsInternal
	System.Void set_Flags(System.UInt32 value)
		this.m_Flags = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptionsInternal
	System.Boolean get_UseManualAudioInput()
		System.Int32 m_UseManualAudioInput = this.m_UseManualAudioInput

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptionsInternal
	System.Void set_UseManualAudioInput(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptionsInternal
	System.Boolean get_UseManualAudioOutput()
		System.Int32 m_UseManualAudioOutput = this.m_UseManualAudioOutput

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptionsInternal
	System.Void set_UseManualAudioOutput(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptionsInternal
	System.Boolean get_LocalAudioDeviceInputStartsMuted()
		System.Int32 m_LocalAudioDeviceInputStartsMuted = this.m_LocalAudioDeviceInputStartsMuted

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptionsInternal
	System.Void set_LocalAudioDeviceInputStartsMuted(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptionsInternal
	System.Void Set(Epic.OnlineServices.Lobby.LocalRTCOptions other)

		if (other != 0)
		    System.UInt32 Flags = other.<Flags>k__BackingField
		    this.m_Flags = Flags

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    local3 = local6

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    local3 = local9

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptionsInternal
	System.Void Dispose()


