Type: AudioBuffer


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBuffer
	System.Int16[] get_Frames()
		System.Int16[] Frames = this.<Frames>k__BackingField
		return Frames



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBuffer
	System.Void set_Frames(System.Int16[] value)
		this.<Frames>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBuffer
	System.UInt32 get_SampleRate()
		System.UInt32 SampleRate = this.<SampleRate>k__BackingField
		return SampleRate



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBuffer
	System.Void set_SampleRate(System.UInt32 value)
		this.<SampleRate>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBuffer
	System.UInt32 get_Channels()
		System.UInt32 Channels = this.<Channels>k__BackingField
		return Channels



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBuffer
	System.Void set_Channels(System.UInt32 value)
		this.<Channels>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBuffer
	System.Void Set(System.Nullable`1<Epic.OnlineServices.RTCAudio.AudioBufferInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.Int16>()
		    this.<Frames>k__BackingField = local4

		    T value2 = .Value
		      = .
		    this.<SampleRate>k__BackingField = value2

		    T value3 = .Value
		      = .
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBuffer
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1822D96DC
            endif
		endif
        

		T value = .Value
		  = .

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.Int16>()
		this.<Frames>k__BackingField = AudioBufferInternal

		T value2 = .Value
		  = .
		this.<SampleRate>k__BackingField = value2

		T value3 = .Value
		  = .
		return

		INSN_1822D96DC:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBuffer
	System.Void .ctor()

		base..ctor()
		return


