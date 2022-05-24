Type: EventInstance


	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getDescription(FMOD.Studio.EventDescription& description)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getVolume(System.Single& volume)
		ulong local2 = 0
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getVolume(System.Single& volume, System.Single& finalvolume)
		. = 10
		. = 35
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT setVolume(System.Single volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getPitch(System.Single& pitch)
		ulong local2 = 0
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getPitch(System.Single& pitch, System.Single& finalpitch)
		. = 10
		. = 34
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT setPitch(System.Single pitch)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT get3DAttributes(FMOD.ATTRIBUTES_3D& attributes)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT set3DAttributes(FMOD.ATTRIBUTES_3D attributes)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getListenerMask(System.UInt32& mask)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT setListenerMask(System.UInt32 mask)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getProperty(FMOD.Studio.EVENT_PROPERTY index, System.Single& value)
		System.Int32 local3 = index.value__
		. = 10
		. = 37
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT setProperty(FMOD.Studio.EVENT_PROPERTY index, System.Single value)
		System.Int32 local3 = index.value__
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getReverbLevel(System.Int32 index, System.Single& level)
		. = 10
		. = 40
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT setReverbLevel(System.Int32 index, System.Single level)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getPaused(System.Boolean& paused)
		System.Boolean local11 =  != 0
		paused.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT setPaused(System.Boolean paused)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT start()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT stop(FMOD.Studio.STOP_MODE mode)
		System.Int32 local2 = mode.value__
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getTimelinePosition(System.Int32& position)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT setTimelinePosition(System.Int32 position)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getPlaybackState(FMOD.Studio.PLAYBACK_STATE& state)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getChannelGroup(FMOD.ChannelGroup& group)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT release()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT isVirtual(System.Boolean& virtualstate)
		System.Boolean local11 =  != 0
		virtualstate.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getParameterByID(FMOD.Studio.PARAMETER_ID id, System.Single& value)
		ulong local3 = 0
		. = 10
		. = 42
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getParameterByID(FMOD.Studio.PARAMETER_ID id, System.Single& value, System.Single& finalvalue)
		. = 10
		. = 42
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT setParameterByID(FMOD.Studio.PARAMETER_ID id, System.Single value, System.Boolean ignoreseekspeed)
		. = 10
		. = 42
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT setParametersByIDs(FMOD.Studio.PARAMETER_ID[] ids, System.Single[] values, System.Int32 count, System.Boolean ignoreseekspeed)
		. = 10
		. = 44
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getParameterByName(System.String name, System.Single& value)
		ulong local3 = 0

		FMOD.RESULT parameterByName = this.getParameterByName(name, value, local3) //(String name, Single& value, Single& finalvalue)
		return parameterByName



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getParameterByName(System.String name, System.Single& value, System.Single& finalvalue)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(name) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_1815D6AA5
        endif

		INSN_1815D6AA5:

		if (constant18 != 0)
            goto INSN_1815D6ACC
        endif
		return local16
		throw new System.NullReferenceException()

		INSN_1815D6ACC:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT setParameterByName(System.String name, System.Single value, System.Boolean ignoreseekspeed)
		ulong local5 = 0
		ulong local6 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(name) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_1815D770D
        endif

		INSN_1815D770D:

		if (constant18 != 0)
            goto INSN_1815D7737
        endif
		return local17
		throw new System.NullReferenceException()

		INSN_1815D7737:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT triggerCue()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT setCallback(FMOD.Studio.EVENT_CALLBACK callback, FMOD.Studio.EVENT_CALLBACK_TYPE callbackmask)
		System.UInt32 local3 = callbackmask.value__
		. = 10
		. = 37
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getUserData(System.IntPtr& userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT setUserData(System.IntPtr userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getCPUUsage(System.UInt32& exclusive, System.UInt32& inclusive)
		. = 10
		. = 37
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	FMOD.RESULT getMemoryUsage(FMOD.Studio.MEMORY_USAGE& memoryusage)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static System.Boolean FMOD_Studio_EventInstance_IsValid(System.IntPtr _event)
		System.Boolean local9 = constant5 != 0
		return local9



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_GetDescription(System.IntPtr _event, System.IntPtr& description)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_GetVolume(System.IntPtr _event, System.Single& volume, System.Single& finalvolume)
		. = 10
		. = 35
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_SetVolume(System.IntPtr _event, System.Single volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_GetPitch(System.IntPtr _event, System.Single& pitch, System.Single& finalpitch)
		. = 10
		. = 34
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_SetPitch(System.IntPtr _event, System.Single pitch)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_Get3DAttributes(System.IntPtr _event, FMOD.ATTRIBUTES_3D& attributes)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_Set3DAttributes(System.IntPtr _event, FMOD.ATTRIBUTES_3D& attributes)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_GetListenerMask(System.IntPtr _event, System.UInt32& mask)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_SetListenerMask(System.IntPtr _event, System.UInt32 mask)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_GetProperty(System.IntPtr _event, FMOD.Studio.EVENT_PROPERTY index, System.Single& value)
		System.Int32 local3 = index.value__
		. = 10
		. = 37
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_SetProperty(System.IntPtr _event, FMOD.Studio.EVENT_PROPERTY index, System.Single value)
		System.Int32 local3 = index.value__
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_GetReverbLevel(System.IntPtr _event, System.Int32 index, System.Single& level)
		. = 10
		. = 40
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_SetReverbLevel(System.IntPtr _event, System.Int32 index, System.Single level)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_GetPaused(System.IntPtr _event, System.Boolean& paused)
		System.Boolean local11 =  != 0
		paused.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_SetPaused(System.IntPtr _event, System.Boolean paused)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_Start(System.IntPtr _event)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_Stop(System.IntPtr _event, FMOD.Studio.STOP_MODE mode)
		System.Int32 local2 = mode.value__
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_GetTimelinePosition(System.IntPtr _event, System.Int32& position)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_SetTimelinePosition(System.IntPtr _event, System.Int32 position)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_GetPlaybackState(System.IntPtr _event, FMOD.Studio.PLAYBACK_STATE& state)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_GetChannelGroup(System.IntPtr _event, System.IntPtr& group)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_Release(System.IntPtr _event)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_IsVirtual(System.IntPtr _event, System.Boolean& virtualstate)
		System.Boolean local11 =  != 0
		virtualstate.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_GetParameterByName(System.IntPtr _event, System.Byte[] name, System.Single& value, System.Single& finalvalue)
		. = 10
		. = 44
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_SetParameterByName(System.IntPtr _event, System.Byte[] name, System.Single value, System.Boolean ignoreseekspeed)
		ulong local4 = 0
		. = 10
		. = 44
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_GetParameterByID(System.IntPtr _event, FMOD.Studio.PARAMETER_ID id, System.Single& value, System.Single& finalvalue)
		. = 10
		. = 42
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_SetParameterByID(System.IntPtr _event, FMOD.Studio.PARAMETER_ID id, System.Single value, System.Boolean ignoreseekspeed)
		. = 10
		. = 42
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_SetParametersByIDs(System.IntPtr _event, FMOD.Studio.PARAMETER_ID[] ids, System.Single[] values, System.Int32 count, System.Boolean ignoreseekspeed)
		. = 10
		. = 44
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_TriggerCue(System.IntPtr _event)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_SetCallback(System.IntPtr _event, FMOD.Studio.EVENT_CALLBACK callback, FMOD.Studio.EVENT_CALLBACK_TYPE callbackmask)
		System.UInt32 local3 = callbackmask.value__
		. = 10
		. = 37

		_event.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_GetUserData(System.IntPtr _event, System.IntPtr& userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_SetUserData(System.IntPtr _event, System.IntPtr userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_GetCPUUsage(System.IntPtr _event, System.UInt32& exclusive, System.UInt32& inclusive)
		. = 10
		. = 37
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	static FMOD.RESULT FMOD_Studio_EventInstance_GetMemoryUsage(System.IntPtr _event, FMOD.Studio.MEMORY_USAGE& memoryusage)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	System.Void .ctor(System.IntPtr ptr)
		this.handle = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	System.Boolean hasHandle()

		[instruction error - managed method being called is null]
		return IntPtr



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	System.Void clearHandle()
		return
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventInstance
	System.Boolean isValid()

		[instruction error - managed method being called is null]

		if (IntPtr == 0)
		    return IntPtr
		endif
        
		System.Boolean local11 = constant11 != 0
		return local11


