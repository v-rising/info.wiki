Type: ChannelGroup


	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT release()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT addGroup(FMOD.ChannelGroup group, System.Boolean propagatedspclock)
		return constant9



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT addGroup(FMOD.ChannelGroup group, System.Boolean propagatedspclock, FMOD.DSPConnection& connection)
		. = 10
		. = 27
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getNumGroups(System.Int32& numgroups)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getGroup(System.Int32 index, FMOD.ChannelGroup& group)
		. = 10
		. = 27
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getParentGroup(FMOD.ChannelGroup& group)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getName(System.String& name, System.Int32 namelen)
		ulong local4 = 0

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(namelen) //(Int32 cb)
		ulong local14 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.String string = freeHelper.stringFromNative(intPtr) //(IntPtr nativePtr)
		name. = string

		if (freeHelper != 0)
		endif
        

		if (constant21 != 0)
            goto INSN_182FD7819
        endif

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)
		return local13
		throw new System.NullReferenceException()

		INSN_182FD7819:



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getNumChannels(System.Int32& numchannels)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getChannel(System.Int32 index, FMOD.Channel& channel)
		. = 10
		. = 29
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getSystemObject(FMOD.System& system)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT stop()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setPaused(System.Boolean paused)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getPaused(System.Boolean& paused)
		System.Boolean local11 =  != 0
		paused.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setVolume(System.Single volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getVolume(System.Single& volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setVolumeRamp(System.Boolean ramp)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getVolumeRamp(System.Boolean& ramp)
		System.Boolean local11 =  != 0
		ramp.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getAudibility(System.Single& audibility)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setPitch(System.Single pitch)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getPitch(System.Single& pitch)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setMute(System.Boolean mute)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getMute(System.Boolean& mute)
		System.Boolean local11 =  != 0
		mute.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setReverbProperties(System.Int32 instance, System.Single wet)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getReverbProperties(System.Int32 instance, System.Single& wet)
		. = 10
		. = 38
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setLowPassGain(System.Single gain)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getLowPassGain(System.Single& gain)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setMode(FMOD.MODE mode)
		System.UInt32 local2 = mode.value__
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getMode(FMOD.MODE& mode)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setCallback(FMOD.CHANNELCONTROL_CALLBACK callback)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT isPlaying(System.Boolean& isplaying)
		System.Boolean local11 =  != 0
		isplaying.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setPan(System.Single pan)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setMixLevelsOutput(System.Single frontleft, System.Single frontright, System.Single center, System.Single lfe, System.Single surroundleft, System.Single surroundright, System.Single backleft, System.Single backright)
		. = 10
		. = 37
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setMixLevelsInput(System.Single[] levels, System.Int32 numlevels)
		ulong local3 = 0
		. = 10
		. = 36
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setMixMatrix(System.Single[] matrix, System.Int32 outchannels, System.Int32 inchannels, System.Int32 inchannel_hop)
		. = 10
		. = 31
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getMixMatrix(System.Single[] matrix, System.Int32& outchannels, System.Int32& inchannels, System.Int32 inchannel_hop)
		. = 10
		. = 31
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getDSPClock(System.UInt64& dspclock, System.UInt64& parentclock)
		. = 10
		. = 30
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setDelay(System.UInt64 dspclock_start, System.UInt64 dspclock_end, System.Boolean stopchannels)
		. = 10
		. = 27
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getDelay(System.UInt64& dspclock_start, System.UInt64& dspclock_end)
		return constant9



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getDelay(System.UInt64& dspclock_start, System.UInt64& dspclock_end, System.Boolean& stopchannels)
		. = 10
		. = 27
		System.Boolean local9 =  != 0
		stopchannels.m_value = local9
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT addFadePoint(System.UInt64 dspclock, System.Single volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setFadePointRamp(System.UInt64 dspclock, System.Single volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT removeFadePoints(System.UInt64 dspclock_start, System.UInt64 dspclock_end)
		. = 10
		. = 35
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getFadePoints(System.UInt32& numpoints, System.UInt64[] point_dspclock, System.Single[] point_volume)
		. = 10
		. = 32
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getDSP(System.Int32 index, FMOD.DSP& dsp)
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT addDSP(System.Int32 index, FMOD.DSP dsp)
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT removeDSP(FMOD.DSP dsp)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getNumDSPs(System.Int32& numdsps)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setDSPIndex(FMOD.DSP dsp, System.Int32 index)
		. = 10
		. = 30
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getDSPIndex(FMOD.DSP dsp, System.Int32& index)
		. = 10
		. = 30
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT set3DAttributes(FMOD.VECTOR& pos, FMOD.VECTOR& vel)
		. = 10
		. = 34
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT get3DAttributes(FMOD.VECTOR& pos, FMOD.VECTOR& vel)
		. = 10
		. = 34
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT set3DMinMaxDistance(System.Single mindistance, System.Single maxdistance)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT get3DMinMaxDistance(System.Single& mindistance, System.Single& maxdistance)
		. = 10
		. = 38
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT set3DConeSettings(System.Single insideconeangle, System.Single outsideconeangle, System.Single outsidevolume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT get3DConeSettings(System.Single& insideconeangle, System.Single& outsideconeangle, System.Single& outsidevolume)
		. = 10
		. = 36
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT set3DConeOrientation(FMOD.VECTOR& orientation)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT get3DConeOrientation(FMOD.VECTOR& orientation)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT set3DCustomRolloff(FMOD.VECTOR& points, System.Int32 numpoints)
		. = 10
		. = 37
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT get3DCustomRolloff(System.IntPtr& points, System.Int32& numpoints)
		. = 10
		. = 37
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT set3DOcclusion(System.Single directocclusion, System.Single reverbocclusion)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT get3DOcclusion(System.Single& directocclusion, System.Single& reverbocclusion)
		. = 10
		. = 33
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT set3DSpread(System.Single angle)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT get3DSpread(System.Single& angle)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT set3DLevel(System.Single level)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT get3DLevel(System.Single& level)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT set3DDopplerLevel(System.Single level)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT get3DDopplerLevel(System.Single& level)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT set3DDistanceFilter(System.Boolean custom, System.Single customLevel, System.Single centerFreq)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT get3DDistanceFilter(System.Boolean& custom, System.Single& customLevel, System.Single& centerFreq)
		. = 10
		. = 38
		System.Boolean local9 =  != 0
		custom.m_value = local9
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT setUserData(System.IntPtr userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	FMOD.RESULT getUserData(System.IntPtr& userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Release(System.IntPtr channelgroup)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_AddGroup(System.IntPtr channelgroup, System.IntPtr group, System.Boolean propagatedspclock, System.IntPtr zero)
		. = 10
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_AddGroup(System.IntPtr channelgroup, System.IntPtr group, System.Boolean propagatedspclock, System.IntPtr& connection)
		. = 10
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetNumGroups(System.IntPtr channelgroup, System.Int32& numgroups)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetGroup(System.IntPtr channelgroup, System.Int32 index, System.IntPtr& group)
		. = 10
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetParentGroup(System.IntPtr channelgroup, System.IntPtr& group)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetName(System.IntPtr channelgroup, System.IntPtr name, System.Int32 namelen)
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetNumChannels(System.IntPtr channelgroup, System.Int32& numchannels)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetChannel(System.IntPtr channelgroup, System.Int32 index, System.IntPtr& channel)
		. = 10
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetSystemObject(System.IntPtr channelgroup, System.IntPtr& system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Stop(System.IntPtr channelgroup)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetPaused(System.IntPtr channelgroup, System.Boolean paused)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetPaused(System.IntPtr channelgroup, System.Boolean& paused)
		System.Boolean local11 =  != 0
		paused.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetVolume(System.IntPtr channelgroup, System.Single volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetVolume(System.IntPtr channelgroup, System.Single& volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetVolumeRamp(System.IntPtr channelgroup, System.Boolean ramp)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetVolumeRamp(System.IntPtr channelgroup, System.Boolean& ramp)
		System.Boolean local11 =  != 0
		ramp.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetAudibility(System.IntPtr channelgroup, System.Single& audibility)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetPitch(System.IntPtr channelgroup, System.Single pitch)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetPitch(System.IntPtr channelgroup, System.Single& pitch)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetMute(System.IntPtr channelgroup, System.Boolean mute)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetMute(System.IntPtr channelgroup, System.Boolean& mute)
		System.Boolean local11 =  != 0
		mute.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetReverbProperties(System.IntPtr channelgroup, System.Int32 instance, System.Single wet)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetReverbProperties(System.IntPtr channelgroup, System.Int32 instance, System.Single& wet)
		. = 10
		. = 38
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetLowPassGain(System.IntPtr channelgroup, System.Single gain)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetLowPassGain(System.IntPtr channelgroup, System.Single& gain)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetMode(System.IntPtr channelgroup, FMOD.MODE mode)
		System.UInt32 local2 = mode.value__
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetMode(System.IntPtr channelgroup, FMOD.MODE& mode)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetCallback(System.IntPtr channelgroup, FMOD.CHANNELCONTROL_CALLBACK callback)

		channelgroup.GetObjectData()
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_IsPlaying(System.IntPtr channelgroup, System.Boolean& isplaying)
		System.Boolean local11 =  != 0
		isplaying.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetPan(System.IntPtr channelgroup, System.Single pan)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetMixLevelsOutput(System.IntPtr channelgroup, System.Single frontleft, System.Single frontright, System.Single center, System.Single lfe, System.Single surroundleft, System.Single surroundright, System.Single backleft, System.Single backright)
		. = 10
		. = 37
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetMixLevelsInput(System.IntPtr channelgroup, System.Single[] levels, System.Int32 numlevels)
		ulong local3 = 0
		. = 10
		. = 36
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetMixMatrix(System.IntPtr channelgroup, System.Single[] matrix, System.Int32 outchannels, System.Int32 inchannels, System.Int32 inchannel_hop)
		. = 10
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetMixMatrix(System.IntPtr channelgroup, System.Single[] matrix, System.Int32& outchannels, System.Int32& inchannels, System.Int32 inchannel_hop)
		. = 10
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetDSPClock(System.IntPtr channelgroup, System.UInt64& dspclock, System.UInt64& parentclock)
		. = 10
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetDelay(System.IntPtr channelgroup, System.UInt64 dspclock_start, System.UInt64 dspclock_end, System.Boolean stopchannels)
		. = 10
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetDelay(System.IntPtr channelgroup, System.UInt64& dspclock_start, System.UInt64& dspclock_end, System.IntPtr zero)
		. = 10
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetDelay(System.IntPtr channelgroup, System.UInt64& dspclock_start, System.UInt64& dspclock_end, System.Boolean& stopchannels)
		. = 10
		. = 27
		System.Boolean local9 =  != 0
		stopchannels.m_value = local9
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_AddFadePoint(System.IntPtr channelgroup, System.UInt64 dspclock, System.Single volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetFadePointRamp(System.IntPtr channelgroup, System.UInt64 dspclock, System.Single volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_RemoveFadePoints(System.IntPtr channelgroup, System.UInt64 dspclock_start, System.UInt64 dspclock_end)
		. = 10
		. = 35
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetFadePoints(System.IntPtr channelgroup, System.UInt32& numpoints, System.UInt64[] point_dspclock, System.Single[] point_volume)
		. = 10
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetDSP(System.IntPtr channelgroup, System.Int32 index, System.IntPtr& dsp)
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_AddDSP(System.IntPtr channelgroup, System.Int32 index, System.IntPtr dsp)
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_RemoveDSP(System.IntPtr channelgroup, System.IntPtr dsp)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetNumDSPs(System.IntPtr channelgroup, System.Int32& numdsps)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetDSPIndex(System.IntPtr channelgroup, System.IntPtr dsp, System.Int32 index)
		. = 10
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetDSPIndex(System.IntPtr channelgroup, System.IntPtr dsp, System.Int32& index)
		. = 10
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Set3DAttributes(System.IntPtr channelgroup, FMOD.VECTOR& pos, FMOD.VECTOR& vel)
		. = 10
		. = 34
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Get3DAttributes(System.IntPtr channelgroup, FMOD.VECTOR& pos, FMOD.VECTOR& vel)
		. = 10
		. = 34
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Set3DMinMaxDistance(System.IntPtr channelgroup, System.Single mindistance, System.Single maxdistance)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Get3DMinMaxDistance(System.IntPtr channelgroup, System.Single& mindistance, System.Single& maxdistance)
		. = 10
		. = 38
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Set3DConeSettings(System.IntPtr channelgroup, System.Single insideconeangle, System.Single outsideconeangle, System.Single outsidevolume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Get3DConeSettings(System.IntPtr channelgroup, System.Single& insideconeangle, System.Single& outsideconeangle, System.Single& outsidevolume)
		. = 10
		. = 36
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Set3DConeOrientation(System.IntPtr channelgroup, FMOD.VECTOR& orientation)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Get3DConeOrientation(System.IntPtr channelgroup, FMOD.VECTOR& orientation)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Set3DCustomRolloff(System.IntPtr channelgroup, FMOD.VECTOR& points, System.Int32 numpoints)
		. = 10
		. = 37
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Get3DCustomRolloff(System.IntPtr channelgroup, System.IntPtr& points, System.Int32& numpoints)
		. = 10
		. = 37
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Set3DOcclusion(System.IntPtr channelgroup, System.Single directocclusion, System.Single reverbocclusion)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Get3DOcclusion(System.IntPtr channelgroup, System.Single& directocclusion, System.Single& reverbocclusion)
		. = 10
		. = 33
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Set3DSpread(System.IntPtr channelgroup, System.Single angle)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Get3DSpread(System.IntPtr channelgroup, System.Single& angle)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Set3DLevel(System.IntPtr channelgroup, System.Single level)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Get3DLevel(System.IntPtr channelgroup, System.Single& level)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Set3DDopplerLevel(System.IntPtr channelgroup, System.Single level)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Get3DDopplerLevel(System.IntPtr channelgroup, System.Single& level)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Set3DDistanceFilter(System.IntPtr channelgroup, System.Boolean custom, System.Single customLevel, System.Single centerFreq)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_Get3DDistanceFilter(System.IntPtr channelgroup, System.Boolean& custom, System.Single& customLevel, System.Single& centerFreq)
		. = 10
		. = 38
		System.Boolean local9 =  != 0
		custom.m_value = local9
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_SetUserData(System.IntPtr channelgroup, System.IntPtr userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	static FMOD.RESULT FMOD5_ChannelGroup_GetUserData(System.IntPtr channelgroup, System.IntPtr& userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	System.Void .ctor(System.IntPtr ptr)
		this.handle = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	System.Boolean hasHandle()

		[instruction error - managed method being called is null]
		return IntPtr



	Generated Pseudocode:

	Declaring Type: FMOD.ChannelGroup
	System.Void clearHandle()
		return
		return


