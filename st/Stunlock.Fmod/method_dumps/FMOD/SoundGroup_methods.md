Type: SoundGroup


	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT release()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT getSystemObject(FMOD.System& system)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT setMaxAudible(System.Int32 maxaudible)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT getMaxAudible(System.Int32& maxaudible)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT setMaxAudibleBehavior(FMOD.SOUNDGROUP_BEHAVIOR behavior)
		System.Int32 local2 = behavior.value__
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT getMaxAudibleBehavior(FMOD.SOUNDGROUP_BEHAVIOR& behavior)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT setMuteFadeSpeed(System.Single speed)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT getMuteFadeSpeed(System.Single& speed)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT setVolume(System.Single volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT getVolume(System.Single& volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT stop()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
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
            goto INSN_1815E09C9
        endif

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)
		return local13
		throw new System.NullReferenceException()

		INSN_1815E09C9:



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT getNumSounds(System.Int32& numsounds)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT getSound(System.Int32 index, FMOD.Sound& sound)
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT getNumPlaying(System.Int32& numplaying)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT setUserData(System.IntPtr userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	FMOD.RESULT getUserData(System.IntPtr& userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_Release(System.IntPtr soundgroup)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_GetSystemObject(System.IntPtr soundgroup, System.IntPtr& system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_SetMaxAudible(System.IntPtr soundgroup, System.Int32 maxaudible)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_GetMaxAudible(System.IntPtr soundgroup, System.Int32& maxaudible)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_SetMaxAudibleBehavior(System.IntPtr soundgroup, FMOD.SOUNDGROUP_BEHAVIOR behavior)
		System.Int32 local2 = behavior.value__
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_GetMaxAudibleBehavior(System.IntPtr soundgroup, FMOD.SOUNDGROUP_BEHAVIOR& behavior)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_SetMuteFadeSpeed(System.IntPtr soundgroup, System.Single speed)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_GetMuteFadeSpeed(System.IntPtr soundgroup, System.Single& speed)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_SetVolume(System.IntPtr soundgroup, System.Single volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_GetVolume(System.IntPtr soundgroup, System.Single& volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_Stop(System.IntPtr soundgroup)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_GetName(System.IntPtr soundgroup, System.IntPtr name, System.Int32 namelen)
		. = 10
		. = 24
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_GetNumSounds(System.IntPtr soundgroup, System.Int32& numsounds)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_GetSound(System.IntPtr soundgroup, System.Int32 index, System.IntPtr& sound)
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_GetNumPlaying(System.IntPtr soundgroup, System.Int32& numplaying)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_SetUserData(System.IntPtr soundgroup, System.IntPtr userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	static FMOD.RESULT FMOD5_SoundGroup_GetUserData(System.IntPtr soundgroup, System.IntPtr& userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	System.Void .ctor(System.IntPtr ptr)
		this.handle = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	System.Boolean hasHandle()

		[instruction error - managed method being called is null]
		return IntPtr



	Generated Pseudocode:

	Declaring Type: FMOD.SoundGroup
	System.Void clearHandle()
		return
		return


