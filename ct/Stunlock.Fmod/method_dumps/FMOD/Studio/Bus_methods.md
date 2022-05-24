Type: Bus


	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	FMOD.RESULT getID(System.Guid& id)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	FMOD.RESULT getPath(System.String& path)
		ulong local3 = 0
		path. = local3
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(256) //(Int32 cb)

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)

		System.IntPtr intPtr2 = System.Runtime.InteropServices.Marshal.AllocHGlobal(local3) //(Int32 cb)
		intPtr = intPtr2

		System.String string = freeHelper.stringFromNative(intPtr) //(IntPtr nativePtr)
		path. = string

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)

		if (freeHelper != 0)
		endif
        

		if (constant43 != 0)
            goto INSN_182FD1BC4
        endif
		return local29

		INSN_182FD1BC4:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	FMOD.RESULT getVolume(System.Single& volume)
		ulong local2 = 0
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	FMOD.RESULT getVolume(System.Single& volume, System.Single& finalvolume)
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	FMOD.RESULT setVolume(System.Single volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	FMOD.RESULT getPaused(System.Boolean& paused)
		System.Boolean local11 =  != 0
		paused.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	FMOD.RESULT setPaused(System.Boolean paused)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	FMOD.RESULT getMute(System.Boolean& mute)
		System.Boolean local11 =  != 0
		mute.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	FMOD.RESULT setMute(System.Boolean mute)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	FMOD.RESULT stopAllEvents(FMOD.Studio.STOP_MODE mode)
		System.Int32 local2 = mode.value__
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	FMOD.RESULT lockChannelGroup()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	FMOD.RESULT unlockChannelGroup()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	FMOD.RESULT getChannelGroup(FMOD.ChannelGroup& group)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	FMOD.RESULT getCPUUsage(System.UInt32& exclusive, System.UInt32& inclusive)
		. = 10
		. = 27
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	FMOD.RESULT getMemoryUsage(FMOD.Studio.MEMORY_USAGE& memoryusage)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	static System.Boolean FMOD_Studio_Bus_IsValid(System.IntPtr bus)
		System.Boolean local9 = constant5 != 0
		return local9



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	static FMOD.RESULT FMOD_Studio_Bus_GetID(System.IntPtr bus, System.Guid& id)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	static FMOD.RESULT FMOD_Studio_Bus_GetPath(System.IntPtr bus, System.IntPtr path, System.Int32 size, System.Int32& retrieved)
		. = 10
		. = 23
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	static FMOD.RESULT FMOD_Studio_Bus_GetVolume(System.IntPtr bus, System.Single& volume, System.Single& finalvolume)
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	static FMOD.RESULT FMOD_Studio_Bus_SetVolume(System.IntPtr bus, System.Single volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	static FMOD.RESULT FMOD_Studio_Bus_GetPaused(System.IntPtr bus, System.Boolean& paused)
		System.Boolean local11 =  != 0
		paused.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	static FMOD.RESULT FMOD_Studio_Bus_SetPaused(System.IntPtr bus, System.Boolean paused)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	static FMOD.RESULT FMOD_Studio_Bus_GetMute(System.IntPtr bus, System.Boolean& mute)
		System.Boolean local11 =  != 0
		mute.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	static FMOD.RESULT FMOD_Studio_Bus_SetMute(System.IntPtr bus, System.Boolean mute)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	static FMOD.RESULT FMOD_Studio_Bus_StopAllEvents(System.IntPtr bus, FMOD.Studio.STOP_MODE mode)
		System.Int32 local2 = mode.value__
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	static FMOD.RESULT FMOD_Studio_Bus_LockChannelGroup(System.IntPtr bus)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	static FMOD.RESULT FMOD_Studio_Bus_UnlockChannelGroup(System.IntPtr bus)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	static FMOD.RESULT FMOD_Studio_Bus_GetChannelGroup(System.IntPtr bus, System.IntPtr& group)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	static FMOD.RESULT FMOD_Studio_Bus_GetCPUUsage(System.IntPtr bus, System.UInt32& exclusive, System.UInt32& inclusive)
		. = 10
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	static FMOD.RESULT FMOD_Studio_Bus_GetMemoryUsage(System.IntPtr bus, FMOD.Studio.MEMORY_USAGE& memoryusage)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	System.Void .ctor(System.IntPtr ptr)
		this.handle = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	System.Boolean hasHandle()

		[instruction error - managed method being called is null]
		return IntPtr



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	System.Void clearHandle()
		return
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bus
	System.Boolean isValid()

		[instruction error - managed method being called is null]

		if (IntPtr == 0)
		    return IntPtr
		endif
        
		System.Boolean local11 = constant11 != 0
		return local11


