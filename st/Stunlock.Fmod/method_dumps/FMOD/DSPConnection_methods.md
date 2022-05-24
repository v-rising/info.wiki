Type: DSPConnection


	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	FMOD.RESULT getInput(FMOD.DSP& input)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	FMOD.RESULT getOutput(FMOD.DSP& output)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	FMOD.RESULT setMix(System.Single volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	FMOD.RESULT getMix(System.Single& volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	FMOD.RESULT setMixMatrix(System.Single[] matrix, System.Int32 outchannels, System.Int32 inchannels, System.Int32 inchannel_hop)
		. = 10
		. = 32
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	FMOD.RESULT getMixMatrix(System.Single[] matrix, System.Int32& outchannels, System.Int32& inchannels, System.Int32 inchannel_hop)
		. = 10
		. = 32
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	FMOD.RESULT getType(FMOD.DSPCONNECTION_TYPE& type)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	FMOD.RESULT setUserData(System.IntPtr userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	FMOD.RESULT getUserData(System.IntPtr& userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	static FMOD.RESULT FMOD5_DSPConnection_GetInput(System.IntPtr dspconnection, System.IntPtr& input)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	static FMOD.RESULT FMOD5_DSPConnection_GetOutput(System.IntPtr dspconnection, System.IntPtr& output)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	static FMOD.RESULT FMOD5_DSPConnection_SetMix(System.IntPtr dspconnection, System.Single volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	static FMOD.RESULT FMOD5_DSPConnection_GetMix(System.IntPtr dspconnection, System.Single& volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	static FMOD.RESULT FMOD5_DSPConnection_SetMixMatrix(System.IntPtr dspconnection, System.Single[] matrix, System.Int32 outchannels, System.Int32 inchannels, System.Int32 inchannel_hop)
		. = 10
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	static FMOD.RESULT FMOD5_DSPConnection_GetMixMatrix(System.IntPtr dspconnection, System.Single[] matrix, System.Int32& outchannels, System.Int32& inchannels, System.Int32 inchannel_hop)
		. = 10
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	static FMOD.RESULT FMOD5_DSPConnection_GetType(System.IntPtr dspconnection, FMOD.DSPCONNECTION_TYPE& type)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	static FMOD.RESULT FMOD5_DSPConnection_SetUserData(System.IntPtr dspconnection, System.IntPtr userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	static FMOD.RESULT FMOD5_DSPConnection_GetUserData(System.IntPtr dspconnection, System.IntPtr& userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	System.Void .ctor(System.IntPtr ptr)
		this.handle = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	System.Boolean hasHandle()

		[instruction error - managed method being called is null]
		return IntPtr



	Generated Pseudocode:

	Declaring Type: FMOD.DSPConnection
	System.Void clearHandle()
		return
		return


