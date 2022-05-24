Type: AudioBufferInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBufferInternal
	System.Int16[] get_Frames()
		System.IntPtr m_Frames = this.m_Frames

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.Int16>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBufferInternal
	System.Void set_Frames(System.Int16[] value)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Int16>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBufferInternal
	System.UInt32 get_SampleRate()
		System.UInt32 m_SampleRate = this.m_SampleRate
		return m_SampleRate



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBufferInternal
	System.Void set_SampleRate(System.UInt32 value)
		this.m_SampleRate = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBufferInternal
	System.UInt32 get_Channels()
		System.UInt32 m_Channels = this.m_Channels
		return m_Channels



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBufferInternal
	System.Void set_Channels(System.UInt32 value)
		this.m_Channels = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBufferInternal
	System.Void Set(Epic.OnlineServices.RTCAudio.AudioBuffer other)

		if (other != 0)
		    System.Int16[] Frames = other.<Frames>k__BackingField

		    this.Frames = Frames
		    System.UInt32 SampleRate = other.<SampleRate>k__BackingField
		    this.m_SampleRate = SampleRate
		    System.UInt32 Channels = other.<Channels>k__BackingField
		    this.m_Channels = Channels
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBufferInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_Frames()
		          = other.
		        this.m_SampleRate = local2
		          = other.
		        this.m_Channels = local2
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBufferInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


