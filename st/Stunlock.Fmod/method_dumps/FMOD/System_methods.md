Type: System


	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT release()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setOutput(FMOD.OUTPUTTYPE output)
		System.Int32 local2 = output.value__
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getOutput(FMOD.OUTPUTTYPE& output)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getNumDrivers(System.Int32& numdrivers)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getDriverInfo(System.Int32 id, System.String& name, System.Int32 namelen, System.Guid& guid, System.Int32& systemrate, FMOD.SPEAKERMODE& speakermode, System.Int32& speakermodechannels)
		ulong local9 = 0

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(namelen) //(Int32 cb)

		FMOD.RESULT rESULT = FMOD.System.FMOD5_System_GetDriverInfo()
		System.Int32 local17 = rESULT.value__
		ulong local18 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.String string = freeHelper.stringFromNative(intPtr) //(IntPtr nativePtr)
		name. = string

		if (freeHelper != 0)
		endif
        

		if (constant20 != 0)
            goto INSN_1815EDD4E
        endif

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)
		System.Int32 local24 = rESULT.value__
		return local24
		throw new System.NullReferenceException()

		INSN_1815EDD4E:



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getDriverInfo(System.Int32 id, System.Guid& guid, System.Int32& systemrate, FMOD.SPEAKERMODE& speakermode, System.Int32& speakermodechannels)

		FMOD.RESULT rESULT = FMOD.System.FMOD5_System_GetDriverInfo()
		return rESULT



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setDriver(System.Int32 driver)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getDriver(System.Int32& driver)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setSoftwareChannels(System.Int32 numsoftwarechannels)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getSoftwareChannels(System.Int32& numsoftwarechannels)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setSoftwareFormat(System.Int32 samplerate, FMOD.SPEAKERMODE speakermode, System.Int32 numrawspeakers)
		System.Int32 local4 = speakermode.value__
		. = 10
		. = 30
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getSoftwareFormat(System.Int32& samplerate, FMOD.SPEAKERMODE& speakermode, System.Int32& numrawspeakers)
		. = 10
		. = 30
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setDSPBufferSize(System.UInt32 bufferlength, System.Int32 numbuffers)
		. = 10
		. = 29
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getDSPBufferSize(System.UInt32& bufferlength, System.Int32& numbuffers)
		. = 10
		. = 29
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setFileSystem(FMOD.FILE_OPEN_CALLBACK useropen, FMOD.FILE_CLOSE_CALLBACK userclose, FMOD.FILE_READ_CALLBACK userread, FMOD.FILE_SEEK_CALLBACK userseek, FMOD.FILE_ASYNCREAD_CALLBACK userasyncread, FMOD.FILE_ASYNCCANCEL_CALLBACK userasynccancel, System.Int32 blockalign)
		. = 10
		. = 26
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT attachFileSystem(FMOD.FILE_OPEN_CALLBACK useropen, FMOD.FILE_CLOSE_CALLBACK userclose, FMOD.FILE_READ_CALLBACK userread, FMOD.FILE_SEEK_CALLBACK userseek)
		. = 10
		. = 29
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setAdvancedSettings(FMOD.ADVANCEDSETTINGS& settings)
		System.Int32 maxVorbisCodecs = settings.maxVorbisCodecs
		System.Int32 aSIONumChannels = settings.ASIONumChannels
		System.IntPtr aSIOSpeakerList = settings.ASIOSpeakerList
		System.UInt16 profilePort = settings.profilePort
		System.Int32 dSPBufferPoolSize = settings.DSPBufferPoolSize

		System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf<FMOD.ADVANCEDSETTINGS>()
		settings.cbSize = int32
		return constant18



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getAdvancedSettings(FMOD.ADVANCEDSETTINGS& settings)
		System.Int32 maxVorbisCodecs = settings.maxVorbisCodecs
		System.Int32 aSIONumChannels = settings.ASIONumChannels
		System.IntPtr aSIOSpeakerList = settings.ASIOSpeakerList
		System.UInt16 profilePort = settings.profilePort
		System.Int32 dSPBufferPoolSize = settings.DSPBufferPoolSize

		System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf<FMOD.ADVANCEDSETTINGS>()
		settings.cbSize = int32
		return constant18



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setCallback(FMOD.SYSTEM_CALLBACK callback, FMOD.SYSTEM_CALLBACK_TYPE callbackmask)
		System.UInt32 local3 = callbackmask.value__
		. = 10
		. = 24
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setPluginPath(System.String path)
		ulong local3 = 0
		ulong local4 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(path) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_1815F0A11
        endif

		INSN_1815F0A11:

		if (constant18 != 0)
            goto INSN_1815F0A2A
        endif
		return local15
		throw new System.NullReferenceException()

		INSN_1815F0A2A:



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT loadPlugin(System.String filename, System.UInt32& handle, System.UInt32 priority)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(filename) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_1815EF775
        endif

		INSN_1815EF775:

		if (constant18 != 0)
            goto INSN_1815EF79C
        endif
		return local16
		throw new System.NullReferenceException()

		INSN_1815EF79C:



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT unloadPlugin(System.UInt32 handle)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getNumNestedPlugins(System.UInt32 handle, System.Int32& count)
		. = 10
		. = 32
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getNestedPlugin(System.UInt32 handle, System.Int32 index, System.UInt32& nestedhandle)
		. = 10
		. = 28
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getNumPlugins(FMOD.PLUGINTYPE plugintype, System.Int32& numplugins)
		System.Int32 local3 = plugintype.value__
		. = 10
		. = 26
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getPluginHandle(FMOD.PLUGINTYPE plugintype, System.Int32 index, System.UInt32& handle)
		System.Int32 local4 = plugintype.value__
		. = 10
		. = 28
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getPluginInfo(System.UInt32 handle, FMOD.PLUGINTYPE& plugintype, System.String& name, System.Int32 namelen, System.UInt32& version)
		. = 18446744073709551614
		ulong local6 = 0

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal()

		FMOD.RESULT rESULT = FMOD.System.FMOD5_System_GetPluginInfo()
		System.Int32 local12 = rESULT.value__
		ulong local13 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.String string = freeHelper.stringFromNative(intPtr) //(IntPtr nativePtr)
		name. = string

		if (freeHelper != 0)
		endif
        

		if (constant18 != 0)
            goto INSN_1815EEA79
        endif

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)
		System.Int32 local19 = rESULT.value__
		return local19
		throw new System.NullReferenceException()

		INSN_1815EEA79:



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getPluginInfo(System.UInt32 handle, FMOD.PLUGINTYPE& plugintype, System.UInt32& version)
		ulong local4 = 0

		FMOD.RESULT rESULT = FMOD.System.FMOD5_System_GetPluginInfo()
		return rESULT



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setOutputByPlugin(System.UInt32 handle)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getOutputByPlugin(System.UInt32& handle)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT createDSPByPlugin(System.UInt32 handle, FMOD.DSP& dsp)
		. = 10
		. = 30
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getDSPInfoByPlugin(System.UInt32 handle, System.IntPtr& description)
		. = 10
		. = 31
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT registerDSP(FMOD.DSP_DESCRIPTION& description, System.UInt32& handle)
		description.pluginsdkversion = 
		description.version = 
		description.create = 
		description.reset = 
		description.process = 
		description.numparameters = 
		description.setparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 0
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT init(System.Int32 maxchannels, FMOD.INITFLAGS flags, System.IntPtr extradriverdata)
		System.UInt32 local4 = flags.value__
		. = 10
		. = 17
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT close()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT update()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setSpeakerPosition(FMOD.SPEAKER speaker, System.Single x, System.Single y, System.Boolean active)
		System.Int32 local5 = speaker.value__
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getSpeakerPosition(FMOD.SPEAKER speaker, System.Single& x, System.Single& y, System.Boolean& active)
		System.Int32 local5 = speaker.value__
		. = 10
		. = 31
		System.Boolean local12 =  != 0
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setStreamBufferSize(System.UInt32 filebuffersize, FMOD.TIMEUNIT filebuffersizetype)
		System.UInt32 local3 = filebuffersizetype.value__
		. = 10
		. = 32
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getStreamBufferSize(System.UInt32& filebuffersize, FMOD.TIMEUNIT& filebuffersizetype)
		. = 10
		. = 32
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT set3DSettings(System.Single dopplerscale, System.Single distancefactor, System.Single rolloffscale)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT get3DSettings(System.Single& dopplerscale, System.Single& distancefactor, System.Single& rolloffscale)
		. = 10
		. = 26
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT set3DNumListeners(System.Int32 numlisteners)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT get3DNumListeners(System.Int32& numlisteners)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT set3DListenerAttributes(System.Int32 listener, FMOD.VECTOR& pos, FMOD.VECTOR& vel, FMOD.VECTOR& forward, FMOD.VECTOR& up)
		. = 10
		. = 36
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT get3DListenerAttributes(System.Int32 listener, FMOD.VECTOR& pos, FMOD.VECTOR& vel, FMOD.VECTOR& forward, FMOD.VECTOR& up)
		. = 10
		. = 36
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT set3DRolloffCallback(FMOD.CB_3D_ROLLOFF_CALLBACK callback)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT mixerSuspend()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT mixerResume()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getDefaultMixMatrix(FMOD.SPEAKERMODE sourcespeakermode, FMOD.SPEAKERMODE targetspeakermode, System.Single[] matrix, System.Int32 matrixhop)
		System.Int32 local6 = targetspeakermode.value__
		System.Int32 local7 = sourcespeakermode.value__
		. = 10
		. = 32
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getSpeakerModeChannels(FMOD.SPEAKERMODE mode, System.Int32& channels)
		System.Int32 local3 = mode.value__
		. = 10
		. = 35
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getVersion(System.UInt32& version)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getOutputHandle(System.IntPtr& handle)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getChannelsPlaying(System.Int32& channels)
		return constant9



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getChannelsPlaying(System.Int32& channels, System.Int32& realchannels)
		. = 10
		. = 31
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getCPUUsage(System.Single& dsp, System.Single& stream, System.Single& geometry, System.Single& update, System.Single& total)
		. = 10
		. = 24
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getCPUUsageEx(System.Single& convolutionThread1, System.Single& convolutionThread2)
		. = 10
		. = 26
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getFileUsage(System.Int64& sampleBytesRead, System.Int64& streamBytesRead, System.Int64& otherBytesRead)
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT createSound(System.String name, FMOD.MODE mode, FMOD.CREATESOUNDEXINFO& exinfo, FMOD.Sound& sound)
		System.UInt32 local6 = mode.value__
		ulong local7 = 0
		ulong local8 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(name) //(String s)

		FMOD.RESULT rESULT = FMOD.System.FMOD5_System_CreateSound()
		System.Int32 local14 = rESULT.value__

		if (freeHelper != 0)
		endif
        

		if (constant12 != 0)
            goto INSN_1815EC91E
        endif
		System.Int32 local16 = rESULT.value__
		return local16
		throw new System.NullReferenceException()

		INSN_1815EC91E:



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT createSound(System.Byte[] data, FMOD.MODE mode, FMOD.CREATESOUNDEXINFO& exinfo, FMOD.Sound& sound)

		FMOD.RESULT rESULT = FMOD.System.FMOD5_System_CreateSound()
		return rESULT



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT createSound(System.IntPtr name_or_data, FMOD.MODE mode, FMOD.CREATESOUNDEXINFO& exinfo, FMOD.Sound& sound)
		System.UInt32 local5 = mode.value__
		exinfo.cbsize = 
		exinfo.defaultfrequency = 
		exinfo.numsubsounds = 
		exinfo.inclusionlistnum = 
		exinfo.pcmsetposcallback = 
		exinfo.dlsname = 
		exinfo.maxpolyphony = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		return constant10



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT createSound(System.String name, FMOD.MODE mode, FMOD.Sound& sound)
		System.UInt32 local4 = mode.value__

		System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf<FMOD.CREATESOUNDEXINFO>()

		FMOD.RESULT rESULT = this.createSound()
		return rESULT



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT createStream(System.String name, FMOD.MODE mode, FMOD.CREATESOUNDEXINFO& exinfo, FMOD.Sound& sound)
		System.UInt32 local6 = mode.value__
		ulong local7 = 0
		ulong local8 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(name) //(String s)

		FMOD.RESULT rESULT = FMOD.System.FMOD5_System_CreateStream()
		System.Int32 local14 = rESULT.value__

		if (freeHelper != 0)
		endif
        

		if (constant12 != 0)
            goto INSN_1815ECF6E
        endif
		System.Int32 local16 = rESULT.value__
		return local16
		throw new System.NullReferenceException()

		INSN_1815ECF6E:



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT createStream(System.Byte[] data, FMOD.MODE mode, FMOD.CREATESOUNDEXINFO& exinfo, FMOD.Sound& sound)

		FMOD.RESULT rESULT = FMOD.System.FMOD5_System_CreateStream()
		return rESULT



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT createStream(System.IntPtr name_or_data, FMOD.MODE mode, FMOD.CREATESOUNDEXINFO& exinfo, FMOD.Sound& sound)
		System.UInt32 local5 = mode.value__
		exinfo.cbsize = 
		exinfo.defaultfrequency = 
		exinfo.numsubsounds = 
		exinfo.inclusionlistnum = 
		exinfo.pcmsetposcallback = 
		exinfo.dlsname = 
		exinfo.maxpolyphony = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		return constant10



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT createStream(System.String name, FMOD.MODE mode, FMOD.Sound& sound)
		System.UInt32 local4 = mode.value__

		System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf<FMOD.CREATESOUNDEXINFO>()

		FMOD.RESULT rESULT = this.createStream()
		return rESULT



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT createDSP(FMOD.DSP_DESCRIPTION& description, FMOD.DSP& dsp)
		description.pluginsdkversion = 
		description.version = 
		description.create = 
		description.reset = 
		description.process = 
		description.numparameters = 
		description.setparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 0
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT createDSPByType(FMOD.DSP_TYPE type, FMOD.DSP& dsp)
		System.Int32 local3 = type.value__
		. = 10
		. = 28
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT createChannelGroup(System.String name, FMOD.ChannelGroup& channelgroup)
		ulong local4 = 0
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(name) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_1815EC23D
        endif

		INSN_1815EC23D:

		if (constant18 != 0)
            goto INSN_1815EC25F
        endif
		return local16
		throw new System.NullReferenceException()

		INSN_1815EC25F:



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT createSoundGroup(System.String name, FMOD.SoundGroup& soundgroup)
		ulong local4 = 0
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(name) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_1815EC7AD
        endif

		INSN_1815EC7AD:

		if (constant18 != 0)
            goto INSN_1815EC7CF
        endif
		return local16
		throw new System.NullReferenceException()

		INSN_1815EC7CF:



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT createReverb3D(FMOD.Reverb3D& reverb)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT playSound(FMOD.Sound sound, FMOD.ChannelGroup channelgroup, System.Boolean paused, FMOD.Channel& channel)
		. = 10
		. = 22
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT playDSP(FMOD.DSP dsp, FMOD.ChannelGroup channelgroup, System.Boolean paused, FMOD.Channel& channel)
		. = 10
		. = 20
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getChannel(System.Int32 channelid, FMOD.Channel& channel)
		. = 10
		. = 23
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getDSPInfoByType(FMOD.DSP_TYPE type, System.IntPtr& description)
		System.Int32 local3 = type.value__
		. = 10
		. = 29
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getMasterChannelGroup(FMOD.ChannelGroup& channelgroup)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getMasterSoundGroup(FMOD.SoundGroup& soundgroup)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT attachChannelGroupToPort(System.UInt32 portType, System.UInt64 portIndex, FMOD.ChannelGroup channelgroup, System.Boolean passThru)
		. = 10
		. = 37
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT detachChannelGroupFromPort(FMOD.ChannelGroup channelgroup)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setReverbProperties(System.Int32 instance, FMOD.REVERB_PROPERTIES& prop)
		. = 10
		. = 32
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getReverbProperties(System.Int32 instance, FMOD.REVERB_PROPERTIES& prop)
		. = 10
		. = 32
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT lockDSP()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT unlockDSP()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getRecordNumDrivers(System.Int32& numdrivers, System.Int32& numconnected)
		. = 10
		. = 32
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getRecordDriverInfo(System.Int32 id, System.String& name, System.Int32 namelen, System.Guid& guid, System.Int32& systemrate, FMOD.SPEAKERMODE& speakermode, System.Int32& speakermodechannels, FMOD.DRIVER_STATE& state)
		ulong local10 = 0

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(namelen) //(Int32 cb)

		FMOD.RESULT rESULT = FMOD.System.FMOD5_System_GetRecordDriverInfo()
		System.Int32 local19 = rESULT.value__
		ulong local20 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.String string = freeHelper.stringFromNative(intPtr) //(IntPtr nativePtr)
		name. = string

		if (freeHelper != 0)
		endif
        

		if (constant21 != 0)
            goto INSN_1815EECDB
        endif

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)
		System.Int32 local26 = rESULT.value__
		return local26
		throw new System.NullReferenceException()

		INSN_1815EECDB:



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getRecordDriverInfo(System.Int32 id, System.Guid& guid, System.Int32& systemrate, FMOD.SPEAKERMODE& speakermode, System.Int32& speakermodechannels, FMOD.DRIVER_STATE& state)

		FMOD.RESULT rESULT = FMOD.System.FMOD5_System_GetRecordDriverInfo()
		return rESULT



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getRecordPosition(System.Int32 id, System.UInt32& position)
		. = 10
		. = 30
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT recordStart(System.Int32 id, FMOD.Sound sound, System.Boolean loop)
		. = 10
		. = 24
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT recordStop(System.Int32 id)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT isRecording(System.Int32 id, System.Boolean& recording)
		. = 10
		. = 24
		System.Boolean local8 =  != 0
		recording.m_value = local8
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT createGeometry(System.Int32 maxpolygons, System.Int32 maxvertices, FMOD.Geometry& geometry)
		. = 10
		. = 27
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setGeometrySettings(System.Single maxworldsize)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getGeometrySettings(System.Single& maxworldsize)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT loadGeometry(System.IntPtr data, System.Int32 datasize, FMOD.Geometry& geometry)
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getGeometryOcclusion(FMOD.VECTOR& listener, FMOD.VECTOR& source, System.Single& direct, System.Single& reverb)
		. = 10
		. = 33
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setNetworkProxy(System.String proxy)
		ulong local3 = 0
		ulong local4 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(proxy) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_1815F06F1
        endif

		INSN_1815F06F1:

		if (constant18 != 0)
            goto INSN_1815F070A
        endif
		return local15
		throw new System.NullReferenceException()

		INSN_1815F070A:



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getNetworkProxy(System.String& proxy, System.Int32 proxylen)
		ulong local4 = 0

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(proxylen) //(Int32 cb)
		ulong local14 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.String string = freeHelper.stringFromNative(intPtr) //(IntPtr nativePtr)
		proxy. = string

		if (freeHelper != 0)
		endif
        

		if (constant21 != 0)
            goto INSN_1815EE409
        endif

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)
		return local13
		throw new System.NullReferenceException()

		INSN_1815EE409:



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setNetworkTimeout(System.Int32 timeout)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getNetworkTimeout(System.Int32& timeout)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT setUserData(System.IntPtr userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	FMOD.RESULT getUserData(System.IntPtr& userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_Release(System.IntPtr system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetOutput(System.IntPtr system, FMOD.OUTPUTTYPE output)
		System.Int32 local2 = output.value__
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetOutput(System.IntPtr system, FMOD.OUTPUTTYPE& output)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetNumDrivers(System.IntPtr system, System.Int32& numdrivers)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetDriverInfo(System.IntPtr system, System.Int32 id, System.IntPtr name, System.Int32 namelen, System.Guid& guid, System.Int32& systemrate, FMOD.SPEAKERMODE& speakermode, System.Int32& speakermodechannels)
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetDriver(System.IntPtr system, System.Int32 driver)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetDriver(System.IntPtr system, System.Int32& driver)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetSoftwareChannels(System.IntPtr system, System.Int32 numsoftwarechannels)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetSoftwareChannels(System.IntPtr system, System.Int32& numsoftwarechannels)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetSoftwareFormat(System.IntPtr system, System.Int32 samplerate, FMOD.SPEAKERMODE speakermode, System.Int32 numrawspeakers)
		System.Int32 local4 = speakermode.value__
		. = 10
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetSoftwareFormat(System.IntPtr system, System.Int32& samplerate, FMOD.SPEAKERMODE& speakermode, System.Int32& numrawspeakers)
		. = 10
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetDSPBufferSize(System.IntPtr system, System.UInt32 bufferlength, System.Int32 numbuffers)
		. = 10
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetDSPBufferSize(System.IntPtr system, System.UInt32& bufferlength, System.Int32& numbuffers)
		. = 10
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetFileSystem(System.IntPtr system, FMOD.FILE_OPEN_CALLBACK useropen, FMOD.FILE_CLOSE_CALLBACK userclose, FMOD.FILE_READ_CALLBACK userread, FMOD.FILE_SEEK_CALLBACK userseek, FMOD.FILE_ASYNCREAD_CALLBACK userasyncread, FMOD.FILE_ASYNCCANCEL_CALLBACK userasynccancel, System.Int32 blockalign)
		. = 10
		. = 26

		system.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_AttachFileSystem(System.IntPtr system, FMOD.FILE_OPEN_CALLBACK useropen, FMOD.FILE_CLOSE_CALLBACK userclose, FMOD.FILE_READ_CALLBACK userread, FMOD.FILE_SEEK_CALLBACK userseek)
		. = 10
		. = 29

		system.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetAdvancedSettings(System.IntPtr system, FMOD.ADVANCEDSETTINGS& settings)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetAdvancedSettings(System.IntPtr system, FMOD.ADVANCEDSETTINGS& settings)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetCallback(System.IntPtr system, FMOD.SYSTEM_CALLBACK callback, FMOD.SYSTEM_CALLBACK_TYPE callbackmask)
		System.UInt32 local3 = callbackmask.value__
		. = 10
		. = 24

		system.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetPluginPath(System.IntPtr system, System.Byte[] path)
		ulong local2 = 0
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_LoadPlugin(System.IntPtr system, System.Byte[] filename, System.UInt32& handle, System.UInt32 priority)
		. = 10
		. = 23
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_UnloadPlugin(System.IntPtr system, System.UInt32 handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetNumNestedPlugins(System.IntPtr system, System.UInt32 handle, System.Int32& count)
		. = 10
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetNestedPlugin(System.IntPtr system, System.UInt32 handle, System.Int32 index, System.UInt32& nestedhandle)
		. = 10
		. = 28
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetNumPlugins(System.IntPtr system, FMOD.PLUGINTYPE plugintype, System.Int32& numplugins)
		System.Int32 local3 = plugintype.value__
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetPluginHandle(System.IntPtr system, FMOD.PLUGINTYPE plugintype, System.Int32 index, System.UInt32& handle)
		System.Int32 local4 = plugintype.value__
		. = 10
		. = 28
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetPluginInfo(System.IntPtr system, System.UInt32 handle, FMOD.PLUGINTYPE& plugintype, System.IntPtr name, System.Int32 namelen, System.UInt32& version)
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetOutputByPlugin(System.IntPtr system, System.UInt32 handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetOutputByPlugin(System.IntPtr system, System.UInt32& handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_CreateDSPByPlugin(System.IntPtr system, System.UInt32 handle, System.IntPtr& dsp)
		. = 10
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetDSPInfoByPlugin(System.IntPtr system, System.UInt32 handle, System.IntPtr& description)
		. = 10
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_RegisterDSP(System.IntPtr system, FMOD.DSP_DESCRIPTION& description, System.UInt32& handle)
		description.pluginsdkversion = 
		description.version = 
		description.create = 
		description.reset = 
		description.process = 
		description.numparameters = 
		description.setparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 0
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_Init(System.IntPtr system, System.Int32 maxchannels, FMOD.INITFLAGS flags, System.IntPtr extradriverdata)
		System.UInt32 local4 = flags.value__
		. = 10
		. = 17
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_Close(System.IntPtr system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_Update(System.IntPtr system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetSpeakerPosition(System.IntPtr system, FMOD.SPEAKER speaker, System.Single x, System.Single y, System.Boolean active)
		System.Int32 local5 = speaker.value__
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetSpeakerPosition(System.IntPtr system, FMOD.SPEAKER speaker, System.Single& x, System.Single& y, System.Boolean& active)
		System.Int32 local5 = speaker.value__
		. = 10
		. = 31
		System.Boolean local12 =  != 0
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetStreamBufferSize(System.IntPtr system, System.UInt32 filebuffersize, FMOD.TIMEUNIT filebuffersizetype)
		System.UInt32 local3 = filebuffersizetype.value__
		. = 10
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetStreamBufferSize(System.IntPtr system, System.UInt32& filebuffersize, FMOD.TIMEUNIT& filebuffersizetype)
		. = 10
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_Set3DSettings(System.IntPtr system, System.Single dopplerscale, System.Single distancefactor, System.Single rolloffscale)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_Get3DSettings(System.IntPtr system, System.Single& dopplerscale, System.Single& distancefactor, System.Single& rolloffscale)
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_Set3DNumListeners(System.IntPtr system, System.Int32 numlisteners)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_Get3DNumListeners(System.IntPtr system, System.Int32& numlisteners)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_Set3DListenerAttributes(System.IntPtr system, System.Int32 listener, FMOD.VECTOR& pos, FMOD.VECTOR& vel, FMOD.VECTOR& forward, FMOD.VECTOR& up)
		. = 10
		. = 36
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_Get3DListenerAttributes(System.IntPtr system, System.Int32 listener, FMOD.VECTOR& pos, FMOD.VECTOR& vel, FMOD.VECTOR& forward, FMOD.VECTOR& up)
		. = 10
		. = 36
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_Set3DRolloffCallback(System.IntPtr system, FMOD.CB_3D_ROLLOFF_CALLBACK callback)

		system.GetObjectData()
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_MixerSuspend(System.IntPtr system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_MixerResume(System.IntPtr system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetDefaultMixMatrix(System.IntPtr system, FMOD.SPEAKERMODE sourcespeakermode, FMOD.SPEAKERMODE targetspeakermode, System.Single[] matrix, System.Int32 matrixhop)
		System.Int32 local6 = targetspeakermode.value__
		System.Int32 local7 = sourcespeakermode.value__
		. = 10
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetSpeakerModeChannels(System.IntPtr system, FMOD.SPEAKERMODE mode, System.Int32& channels)
		System.Int32 local3 = mode.value__
		. = 10
		. = 35
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetVersion(System.IntPtr system, System.UInt32& version)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetOutputHandle(System.IntPtr system, System.IntPtr& handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetChannelsPlaying(System.IntPtr system, System.Int32& channels, System.IntPtr zero)
		. = 10
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetChannelsPlaying(System.IntPtr system, System.Int32& channels, System.Int32& realchannels)
		. = 10
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetCPUUsage(System.IntPtr system, System.Single& dsp, System.Single& stream, System.Single& geometry, System.Single& update, System.Single& total)
		. = 10
		. = 24
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetCPUUsageEx(System.IntPtr system, System.Single& convolutionThread1, System.Single& convolutionThread2)
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetFileUsage(System.IntPtr system, System.Int64& sampleBytesRead, System.Int64& streamBytesRead, System.Int64& otherBytesRead)
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_CreateSound(System.IntPtr system, System.Byte[] name_or_data, FMOD.MODE mode, FMOD.CREATESOUNDEXINFO& exinfo, System.IntPtr& sound)
		ulong local5 = 0
		System.UInt32 local6 = mode.value__
		exinfo.cbsize = 
		exinfo.defaultfrequency = 
		exinfo.numsubsounds = 
		exinfo.inclusionlistnum = 
		exinfo.pcmsetposcallback = 
		exinfo.dlsname = 
		exinfo.maxpolyphony = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		return constant8



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_CreateSound(System.IntPtr system, System.IntPtr name_or_data, FMOD.MODE mode, FMOD.CREATESOUNDEXINFO& exinfo, System.IntPtr& sound)
		System.UInt32 local5 = mode.value__
		exinfo.cbsize = 
		exinfo.defaultfrequency = 
		exinfo.numsubsounds = 
		exinfo.inclusionlistnum = 
		exinfo.pcmsetposcallback = 
		exinfo.dlsname = 
		exinfo.maxpolyphony = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		return constant9



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_CreateStream(System.IntPtr system, System.Byte[] name_or_data, FMOD.MODE mode, FMOD.CREATESOUNDEXINFO& exinfo, System.IntPtr& sound)
		ulong local5 = 0
		System.UInt32 local6 = mode.value__
		exinfo.cbsize = 
		exinfo.defaultfrequency = 
		exinfo.numsubsounds = 
		exinfo.inclusionlistnum = 
		exinfo.pcmsetposcallback = 
		exinfo.dlsname = 
		exinfo.maxpolyphony = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		return constant8



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_CreateStream(System.IntPtr system, System.IntPtr name_or_data, FMOD.MODE mode, FMOD.CREATESOUNDEXINFO& exinfo, System.IntPtr& sound)
		System.UInt32 local5 = mode.value__
		exinfo.cbsize = 
		exinfo.defaultfrequency = 
		exinfo.numsubsounds = 
		exinfo.inclusionlistnum = 
		exinfo.pcmsetposcallback = 
		exinfo.dlsname = 
		exinfo.maxpolyphony = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		exinfo.fileuserclose = 
		return constant9



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_CreateDSP(System.IntPtr system, FMOD.DSP_DESCRIPTION& description, System.IntPtr& dsp)
		description.pluginsdkversion = 
		description.version = 
		description.create = 
		description.reset = 
		description.process = 
		description.numparameters = 
		description.setparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 
		description.getparameterfloat = 0
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_CreateDSPByType(System.IntPtr system, FMOD.DSP_TYPE type, System.IntPtr& dsp)
		System.Int32 local3 = type.value__
		. = 10
		. = 28
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_CreateChannelGroup(System.IntPtr system, System.Byte[] name, System.IntPtr& channelgroup)
		ulong local3 = 0
		. = 10
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_CreateSoundGroup(System.IntPtr system, System.Byte[] name, System.IntPtr& soundgroup)
		ulong local3 = 0
		. = 10
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_CreateReverb3D(System.IntPtr system, System.IntPtr& reverb)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_PlaySound(System.IntPtr system, System.IntPtr sound, System.IntPtr channelgroup, System.Boolean paused, System.IntPtr& channel)
		. = 10
		. = 22
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_PlayDSP(System.IntPtr system, System.IntPtr dsp, System.IntPtr channelgroup, System.Boolean paused, System.IntPtr& channel)
		. = 10
		. = 20
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetChannel(System.IntPtr system, System.Int32 channelid, System.IntPtr& channel)
		. = 10
		. = 23
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetDSPInfoByType(System.IntPtr system, FMOD.DSP_TYPE type, System.IntPtr& description)
		System.Int32 local3 = type.value__
		. = 10
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetMasterChannelGroup(System.IntPtr system, System.IntPtr& channelgroup)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetMasterSoundGroup(System.IntPtr system, System.IntPtr& soundgroup)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_AttachChannelGroupToPort(System.IntPtr system, System.UInt32 portType, System.UInt64 portIndex, System.IntPtr channelgroup, System.Boolean passThru)
		. = 10
		. = 37
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_DetachChannelGroupFromPort(System.IntPtr system, System.IntPtr channelgroup)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetReverbProperties(System.IntPtr system, System.Int32 instance, FMOD.REVERB_PROPERTIES& prop)
		. = 10
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetReverbProperties(System.IntPtr system, System.Int32 instance, FMOD.REVERB_PROPERTIES& prop)
		. = 10
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_LockDSP(System.IntPtr system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_UnlockDSP(System.IntPtr system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetRecordNumDrivers(System.IntPtr system, System.Int32& numdrivers, System.Int32& numconnected)
		. = 10
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetRecordDriverInfo(System.IntPtr system, System.Int32 id, System.IntPtr name, System.Int32 namelen, System.Guid& guid, System.Int32& systemrate, FMOD.SPEAKERMODE& speakermode, System.Int32& speakermodechannels, FMOD.DRIVER_STATE& state)
		. = 10
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetRecordPosition(System.IntPtr system, System.Int32 id, System.UInt32& position)
		. = 10
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_RecordStart(System.IntPtr system, System.Int32 id, System.IntPtr sound, System.Boolean loop)
		. = 10
		. = 24
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_RecordStop(System.IntPtr system, System.Int32 id)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_IsRecording(System.IntPtr system, System.Int32 id, System.Boolean& recording)
		. = 10
		. = 24
		System.Boolean local8 =  != 0
		recording.m_value = local8
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_CreateGeometry(System.IntPtr system, System.Int32 maxpolygons, System.Int32 maxvertices, System.IntPtr& geometry)
		. = 10
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetGeometrySettings(System.IntPtr system, System.Single maxworldsize)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetGeometrySettings(System.IntPtr system, System.Single& maxworldsize)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_LoadGeometry(System.IntPtr system, System.IntPtr data, System.Int32 datasize, System.IntPtr& geometry)
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetGeometryOcclusion(System.IntPtr system, FMOD.VECTOR& listener, FMOD.VECTOR& source, System.Single& direct, System.Single& reverb)
		. = 10
		. = 33
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetNetworkProxy(System.IntPtr system, System.Byte[] proxy)
		ulong local2 = 0
		. = 10
		. = 28
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetNetworkProxy(System.IntPtr system, System.IntPtr proxy, System.Int32 proxylen)
		. = 10
		. = 28
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetNetworkTimeout(System.IntPtr system, System.Int32 timeout)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetNetworkTimeout(System.IntPtr system, System.Int32& timeout)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_SetUserData(System.IntPtr system, System.IntPtr userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	static FMOD.RESULT FMOD5_System_GetUserData(System.IntPtr system, System.IntPtr& userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.System
	System.Void .ctor(System.IntPtr ptr)
		this.handle = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.System
	System.Boolean hasHandle()

		[instruction error - managed method being called is null]
		return IntPtr



	Generated Pseudocode:

	Declaring Type: FMOD.System
	System.Void clearHandle()
		return
		return


