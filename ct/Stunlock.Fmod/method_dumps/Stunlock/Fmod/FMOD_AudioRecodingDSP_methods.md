Type: FMOD_AudioRecodingDSP


	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FMOD_AudioRecodingDSP
	static FMOD.DSP_DESCRIPTION CreateDSPDesc(System.UInt32 version)
		ulong local3 = 0

		System.Text.Encoding aSCII = System.Text.Encoding.ASCII

		System.Byte[] bytes = aSCII.GetBytes("AudioExport") //(String s)

		System.Array.Resize<System.Byte>()
		FMOD.DSP_READCALLBACK dSP_READCALLBACK = new FMOD.DSP_READCALLBACK()
		dSP_READCALLBACK.method_ptr = ReadAudioData
		dSP_READCALLBACK.method = ReadAudioData
		version.m_value = 
		version. = 
		version. = 
		version. = 
		version. = 
		version. = 
		version. = 
		return version
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FMOD_AudioRecodingDSP
	static FMOD.RESULT ReadAudioData(FMOD.DSP_STATE& dsp_state, System.IntPtr inbuffer, System.IntPtr outbuffer, System.UInt32 length, System.Int32 inchannels, System.Int32& outchannels)
		System.Single[] local6 = new System.Single[length]
		 += 16
		Stunlock.Fmod.FMOD_AudioRecodingDSP.OnAudioDataRaw = local6
		System.Single[] _AudioBuffer = Stunlock.Fmod.FMOD_AudioRecodingDSP._AudioBuffer
		ulong local9 = 0

		System.Runtime.InteropServices.Marshal.Copy(inbuffer, _AudioBuffer, local9, length) //(IntPtr source, Single[] destination, Int32 startIndex, Int32 length)
		Stunlock.Fmod.FMOD_AudioRecodingDSP/OnAudioDataCallback onAudioData = Stunlock.Fmod.FMOD_AudioRecodingDSP.OnAudioData
		System.Single[] _AudioBuffer2 = Stunlock.Fmod.FMOD_AudioRecodingDSP._AudioBuffer

		System.Boolean boolean = onAudioData.Invoke()

		if (boolean == False)
		     += 8
		endif
        
		ulong local15 = 0
		return local15
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FMOD_AudioRecodingDSP
	static System.Void .cctor()


