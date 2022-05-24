Type: Channel


	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setFrequency(System.Single frequency)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getFrequency(System.Single& frequency)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setPriority(System.Int32 priority)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getPriority(System.Int32& priority)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setPosition(System.UInt32 position, FMOD.TIMEUNIT postype)
		System.UInt32 local3 = postype.value__
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getPosition(System.UInt32& position, FMOD.TIMEUNIT postype)
		System.UInt32 local3 = postype.value__
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setChannelGroup(FMOD.ChannelGroup channelgroup)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getChannelGroup(FMOD.ChannelGroup& channelgroup)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setLoopCount(System.Int32 loopcount)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getLoopCount(System.Int32& loopcount)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setLoopPoints(System.UInt32 loopstart, FMOD.TIMEUNIT loopstarttype, System.UInt32 loopend, FMOD.TIMEUNIT loopendtype)
		System.UInt32 local5 = loopstarttype.value__
		. = 10
		. = 27
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getLoopPoints(System.UInt32& loopstart, FMOD.TIMEUNIT loopstarttype, System.UInt32& loopend, FMOD.TIMEUNIT loopendtype)
		System.UInt32 local5 = loopstarttype.value__
		. = 10
		. = 27
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT isVirtual(System.Boolean& isvirtual)
		System.Boolean local11 =  != 0
		isvirtual.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getCurrentSound(FMOD.Sound& sound)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getIndex(System.Int32& index)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getSystemObject(FMOD.System& system)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT stop()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setPaused(System.Boolean paused)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getPaused(System.Boolean& paused)
		System.Boolean local11 =  != 0
		paused.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setVolume(System.Single volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getVolume(System.Single& volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setVolumeRamp(System.Boolean ramp)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getVolumeRamp(System.Boolean& ramp)
		System.Boolean local11 =  != 0
		ramp.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getAudibility(System.Single& audibility)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setPitch(System.Single pitch)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getPitch(System.Single& pitch)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setMute(System.Boolean mute)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getMute(System.Boolean& mute)
		System.Boolean local11 =  != 0
		mute.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setReverbProperties(System.Int32 instance, System.Single wet)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getReverbProperties(System.Int32 instance, System.Single& wet)
		. = 10
		. = 33
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setLowPassGain(System.Single gain)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getLowPassGain(System.Single& gain)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setMode(FMOD.MODE mode)
		System.UInt32 local2 = mode.value__
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getMode(FMOD.MODE& mode)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setCallback(FMOD.CHANNELCONTROL_CALLBACK callback)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT isPlaying(System.Boolean& isplaying)
		System.Boolean local11 =  != 0
		isplaying.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setPan(System.Single pan)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setMixLevelsOutput(System.Single frontleft, System.Single frontright, System.Single center, System.Single lfe, System.Single surroundleft, System.Single surroundright, System.Single backleft, System.Single backright)
		. = 10
		. = 32
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setMixLevelsInput(System.Single[] levels, System.Int32 numlevels)
		ulong local3 = 0
		. = 10
		. = 31
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setMixMatrix(System.Single[] matrix, System.Int32 outchannels, System.Int32 inchannels, System.Int32 inchannel_hop)
		. = 10
		. = 26
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getMixMatrix(System.Single[] matrix, System.Int32& outchannels, System.Int32& inchannels, System.Int32 inchannel_hop)
		. = 10
		. = 26
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getDSPClock(System.UInt64& dspclock, System.UInt64& parentclock)
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setDelay(System.UInt64 dspclock_start, System.UInt64 dspclock_end, System.Boolean stopchannels)
		. = 10
		. = 22
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getDelay(System.UInt64& dspclock_start, System.UInt64& dspclock_end)
		return constant9



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getDelay(System.UInt64& dspclock_start, System.UInt64& dspclock_end, System.Boolean& stopchannels)
		. = 10
		. = 22
		System.Boolean local9 =  != 0
		stopchannels.m_value = local9
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT addFadePoint(System.UInt64 dspclock, System.Single volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setFadePointRamp(System.UInt64 dspclock, System.Single volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT removeFadePoints(System.UInt64 dspclock_start, System.UInt64 dspclock_end)
		. = 10
		. = 30
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getFadePoints(System.UInt32& numpoints, System.UInt64[] point_dspclock, System.Single[] point_volume)
		. = 10
		. = 27
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getDSP(System.Int32 index, FMOD.DSP& dsp)
		. = 10
		. = 20
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT addDSP(System.Int32 index, FMOD.DSP dsp)
		. = 10
		. = 20
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT removeDSP(FMOD.DSP dsp)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getNumDSPs(System.Int32& numdsps)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setDSPIndex(FMOD.DSP dsp, System.Int32 index)
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getDSPIndex(FMOD.DSP dsp, System.Int32& index)
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT set3DAttributes(FMOD.VECTOR& pos, FMOD.VECTOR& vel)
		. = 10
		. = 29
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT get3DAttributes(FMOD.VECTOR& pos, FMOD.VECTOR& vel)
		. = 10
		. = 29
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT set3DMinMaxDistance(System.Single mindistance, System.Single maxdistance)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT get3DMinMaxDistance(System.Single& mindistance, System.Single& maxdistance)
		. = 10
		. = 33
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT set3DConeSettings(System.Single insideconeangle, System.Single outsideconeangle, System.Single outsidevolume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT get3DConeSettings(System.Single& insideconeangle, System.Single& outsideconeangle, System.Single& outsidevolume)
		. = 10
		. = 31
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT set3DConeOrientation(FMOD.VECTOR& orientation)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT get3DConeOrientation(FMOD.VECTOR& orientation)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT set3DCustomRolloff(FMOD.VECTOR& points, System.Int32 numpoints)
		. = 10
		. = 32
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT get3DCustomRolloff(System.IntPtr& points, System.Int32& numpoints)
		. = 10
		. = 32
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT set3DOcclusion(System.Single directocclusion, System.Single reverbocclusion)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT get3DOcclusion(System.Single& directocclusion, System.Single& reverbocclusion)
		. = 10
		. = 28
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT set3DSpread(System.Single angle)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT get3DSpread(System.Single& angle)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT set3DLevel(System.Single level)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT get3DLevel(System.Single& level)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT set3DDopplerLevel(System.Single level)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT get3DDopplerLevel(System.Single& level)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT set3DDistanceFilter(System.Boolean custom, System.Single customLevel, System.Single centerFreq)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT get3DDistanceFilter(System.Boolean& custom, System.Single& customLevel, System.Single& centerFreq)
		. = 10
		. = 33
		System.Boolean local9 =  != 0
		custom.m_value = local9
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT setUserData(System.IntPtr userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	FMOD.RESULT getUserData(System.IntPtr& userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetFrequency(System.IntPtr channel, System.Single frequency)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetFrequency(System.IntPtr channel, System.Single& frequency)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetPriority(System.IntPtr channel, System.Int32 priority)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetPriority(System.IntPtr channel, System.Int32& priority)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetPosition(System.IntPtr channel, System.UInt32 position, FMOD.TIMEUNIT postype)
		System.UInt32 local3 = postype.value__
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetPosition(System.IntPtr channel, System.UInt32& position, FMOD.TIMEUNIT postype)
		System.UInt32 local3 = postype.value__
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetChannelGroup(System.IntPtr channel, System.IntPtr channelgroup)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetChannelGroup(System.IntPtr channel, System.IntPtr& channelgroup)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetLoopCount(System.IntPtr channel, System.Int32 loopcount)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetLoopCount(System.IntPtr channel, System.Int32& loopcount)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetLoopPoints(System.IntPtr channel, System.UInt32 loopstart, FMOD.TIMEUNIT loopstarttype, System.UInt32 loopend, FMOD.TIMEUNIT loopendtype)
		System.UInt32 local5 = loopstarttype.value__
		. = 10
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetLoopPoints(System.IntPtr channel, System.UInt32& loopstart, FMOD.TIMEUNIT loopstarttype, System.UInt32& loopend, FMOD.TIMEUNIT loopendtype)
		System.UInt32 local5 = loopstarttype.value__
		. = 10
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_IsVirtual(System.IntPtr channel, System.Boolean& isvirtual)
		System.Boolean local11 =  != 0
		isvirtual.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetCurrentSound(System.IntPtr channel, System.IntPtr& sound)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetIndex(System.IntPtr channel, System.Int32& index)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetSystemObject(System.IntPtr channel, System.IntPtr& system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Stop(System.IntPtr channel)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetPaused(System.IntPtr channel, System.Boolean paused)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetPaused(System.IntPtr channel, System.Boolean& paused)
		System.Boolean local11 =  != 0
		paused.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetVolume(System.IntPtr channel, System.Single volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetVolume(System.IntPtr channel, System.Single& volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetVolumeRamp(System.IntPtr channel, System.Boolean ramp)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetVolumeRamp(System.IntPtr channel, System.Boolean& ramp)
		System.Boolean local11 =  != 0
		ramp.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetAudibility(System.IntPtr channel, System.Single& audibility)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetPitch(System.IntPtr channel, System.Single pitch)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetPitch(System.IntPtr channel, System.Single& pitch)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetMute(System.IntPtr channel, System.Boolean mute)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetMute(System.IntPtr channel, System.Boolean& mute)
		System.Boolean local11 =  != 0
		mute.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetReverbProperties(System.IntPtr channel, System.Int32 instance, System.Single wet)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetReverbProperties(System.IntPtr channel, System.Int32 instance, System.Single& wet)
		. = 10
		. = 33
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetLowPassGain(System.IntPtr channel, System.Single gain)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetLowPassGain(System.IntPtr channel, System.Single& gain)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetMode(System.IntPtr channel, FMOD.MODE mode)
		System.UInt32 local2 = mode.value__
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetMode(System.IntPtr channel, FMOD.MODE& mode)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetCallback(System.IntPtr channel, FMOD.CHANNELCONTROL_CALLBACK callback)

		channel.GetObjectData()
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_IsPlaying(System.IntPtr channel, System.Boolean& isplaying)
		System.Boolean local11 =  != 0
		isplaying.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetPan(System.IntPtr channel, System.Single pan)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetMixLevelsOutput(System.IntPtr channel, System.Single frontleft, System.Single frontright, System.Single center, System.Single lfe, System.Single surroundleft, System.Single surroundright, System.Single backleft, System.Single backright)
		. = 10
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetMixLevelsInput(System.IntPtr channel, System.Single[] levels, System.Int32 numlevels)
		ulong local3 = 0
		. = 10
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetMixMatrix(System.IntPtr channel, System.Single[] matrix, System.Int32 outchannels, System.Int32 inchannels, System.Int32 inchannel_hop)
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetMixMatrix(System.IntPtr channel, System.Single[] matrix, System.Int32& outchannels, System.Int32& inchannels, System.Int32 inchannel_hop)
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetDSPClock(System.IntPtr channel, System.UInt64& dspclock, System.UInt64& parentclock)
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetDelay(System.IntPtr channel, System.UInt64 dspclock_start, System.UInt64 dspclock_end, System.Boolean stopchannels)
		. = 10
		. = 22
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetDelay(System.IntPtr channel, System.UInt64& dspclock_start, System.UInt64& dspclock_end, System.IntPtr zero)
		. = 10
		. = 22
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetDelay(System.IntPtr channel, System.UInt64& dspclock_start, System.UInt64& dspclock_end, System.Boolean& stopchannels)
		. = 10
		. = 22
		System.Boolean local9 =  != 0
		stopchannels.m_value = local9
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_AddFadePoint(System.IntPtr channel, System.UInt64 dspclock, System.Single volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetFadePointRamp(System.IntPtr channel, System.UInt64 dspclock, System.Single volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_RemoveFadePoints(System.IntPtr channel, System.UInt64 dspclock_start, System.UInt64 dspclock_end)
		. = 10
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetFadePoints(System.IntPtr channel, System.UInt32& numpoints, System.UInt64[] point_dspclock, System.Single[] point_volume)
		. = 10
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetDSP(System.IntPtr channel, System.Int32 index, System.IntPtr& dsp)
		. = 10
		. = 20
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_AddDSP(System.IntPtr channel, System.Int32 index, System.IntPtr dsp)
		. = 10
		. = 20
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_RemoveDSP(System.IntPtr channel, System.IntPtr dsp)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetNumDSPs(System.IntPtr channel, System.Int32& numdsps)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetDSPIndex(System.IntPtr channel, System.IntPtr dsp, System.Int32 index)
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetDSPIndex(System.IntPtr channel, System.IntPtr dsp, System.Int32& index)
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Set3DAttributes(System.IntPtr channel, FMOD.VECTOR& pos, FMOD.VECTOR& vel)
		. = 10
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Get3DAttributes(System.IntPtr channel, FMOD.VECTOR& pos, FMOD.VECTOR& vel)
		. = 10
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Set3DMinMaxDistance(System.IntPtr channel, System.Single mindistance, System.Single maxdistance)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Get3DMinMaxDistance(System.IntPtr channel, System.Single& mindistance, System.Single& maxdistance)
		. = 10
		. = 33
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Set3DConeSettings(System.IntPtr channel, System.Single insideconeangle, System.Single outsideconeangle, System.Single outsidevolume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Get3DConeSettings(System.IntPtr channel, System.Single& insideconeangle, System.Single& outsideconeangle, System.Single& outsidevolume)
		. = 10
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Set3DConeOrientation(System.IntPtr channel, FMOD.VECTOR& orientation)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Get3DConeOrientation(System.IntPtr channel, FMOD.VECTOR& orientation)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Set3DCustomRolloff(System.IntPtr channel, FMOD.VECTOR& points, System.Int32 numpoints)
		. = 10
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Get3DCustomRolloff(System.IntPtr channel, System.IntPtr& points, System.Int32& numpoints)
		. = 10
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Set3DOcclusion(System.IntPtr channel, System.Single directocclusion, System.Single reverbocclusion)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Get3DOcclusion(System.IntPtr channel, System.Single& directocclusion, System.Single& reverbocclusion)
		. = 10
		. = 28
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Set3DSpread(System.IntPtr channel, System.Single angle)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Get3DSpread(System.IntPtr channel, System.Single& angle)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Set3DLevel(System.IntPtr channel, System.Single level)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Get3DLevel(System.IntPtr channel, System.Single& level)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Set3DDopplerLevel(System.IntPtr channel, System.Single level)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Get3DDopplerLevel(System.IntPtr channel, System.Single& level)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Set3DDistanceFilter(System.IntPtr channel, System.Boolean custom, System.Single customLevel, System.Single centerFreq)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_Get3DDistanceFilter(System.IntPtr channel, System.Boolean& custom, System.Single& customLevel, System.Single& centerFreq)
		. = 10
		. = 33
		System.Boolean local9 =  != 0
		custom.m_value = local9
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_SetUserData(System.IntPtr channel, System.IntPtr userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	static FMOD.RESULT FMOD5_Channel_GetUserData(System.IntPtr channel, System.IntPtr& userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	System.Void .ctor(System.IntPtr ptr)
		this.handle = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	System.Boolean hasHandle()

		[instruction error - managed method being called is null]
		return IntPtr



	Generated Pseudocode:

	Declaring Type: FMOD.Channel
	System.Void clearHandle()
		return
		return


