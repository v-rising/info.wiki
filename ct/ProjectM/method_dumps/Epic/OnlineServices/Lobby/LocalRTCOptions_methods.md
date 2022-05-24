Type: LocalRTCOptions


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptions
	System.UInt32 get_Flags()
		System.UInt32 Flags = this.<Flags>k__BackingField
		return Flags



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptions
	System.Void set_Flags(System.UInt32 value)
		this.<Flags>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptions
	System.Boolean get_UseManualAudioInput()
		System.Boolean UseManualAudioInput = this.<UseManualAudioInput>k__BackingField
		return UseManualAudioInput



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptions
	System.Void set_UseManualAudioInput(System.Boolean value)
		this.<UseManualAudioInput>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptions
	System.Boolean get_UseManualAudioOutput()
		System.Boolean UseManualAudioOutput = this.<UseManualAudioOutput>k__BackingField
		return UseManualAudioOutput



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptions
	System.Void set_UseManualAudioOutput(System.Boolean value)
		this.<UseManualAudioOutput>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptions
	System.Boolean get_LocalAudioDeviceInputStartsMuted()
		System.Boolean LocalAudioDeviceInputStartsMuted = this.<LocalAudioDeviceInputStartsMuted>k__BackingField
		return LocalAudioDeviceInputStartsMuted



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptions
	System.Void set_LocalAudioDeviceInputStartsMuted(System.Boolean value)
		this.<LocalAudioDeviceInputStartsMuted>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptions
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Lobby.LocalRTCOptionsInternal> other)

		if ( != 0)

		    T value = .Value
		    this.<Flags>k__BackingField = constant9

		    T value2 = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<UseManualAudioInput>k__BackingField = local5

		    T value3 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<UseManualAudioOutput>k__BackingField = local10

		    T value4 = .Value
		      = .
		    Epic.OnlineServices.Lobby.LocalRTCOptionsInternal local16 = other.value

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<LocalAudioDeviceInputStartsMuted>k__BackingField = local14
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptions
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182EF0DAC
            endif
		endif
        

		T value = .Value
		this.<Flags>k__BackingField = constant19

		T value2 = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<UseManualAudioInput>k__BackingField = boolean

		T value3 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<UseManualAudioOutput>k__BackingField = boolean2

		T value4 = .Value
		  = .

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<LocalAudioDeviceInputStartsMuted>k__BackingField = boolean3
		return

		INSN_182EF0DAC:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LocalRTCOptions
	System.Void .ctor()

		base..ctor()
		return


