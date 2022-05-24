Type: Sound


	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT release()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getSystemObject(FMOD.System& system)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT lock(System.UInt32 offset, System.UInt32 length, System.IntPtr& ptr1, System.IntPtr& ptr2, System.UInt32& len1, System.UInt32& len2)
		. = 10
		. = 16
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT unlock(System.IntPtr ptr1, System.IntPtr ptr2, System.UInt32 len1, System.UInt32 len2)
		. = 10
		. = 18
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT setDefaults(System.Single frequency, System.Int32 priority)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getDefaults(System.Single& frequency, System.Int32& priority)
		. = 10
		. = 23
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT set3DMinMaxDistance(System.Single min, System.Single max)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT get3DMinMaxDistance(System.Single& min, System.Single& max)
		. = 10
		. = 31
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT set3DConeSettings(System.Single insideconeangle, System.Single outsideconeangle, System.Single outsidevolume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT get3DConeSettings(System.Single& insideconeangle, System.Single& outsideconeangle, System.Single& outsidevolume)
		. = 10
		. = 29
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT set3DCustomRolloff(FMOD.VECTOR& points, System.Int32 numpoints)
		. = 10
		. = 30
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT get3DCustomRolloff(System.IntPtr& points, System.Int32& numpoints)
		. = 10
		. = 30
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getSubSound(System.Int32 index, FMOD.Sound& subsound)
		. = 10
		. = 23
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getSubSoundParent(FMOD.Sound& parentsound)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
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
            goto INSN_182FFEDA9
        endif

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)
		return local13
		throw new System.NullReferenceException()

		INSN_182FFEDA9:



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getLength(System.UInt32& length, FMOD.TIMEUNIT lengthtype)
		System.UInt32 local3 = lengthtype.value__
		. = 10
		. = 21
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getFormat(FMOD.SOUND_TYPE& type, FMOD.SOUND_FORMAT& format, System.Int32& channels, System.Int32& bits)
		. = 10
		. = 21
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getNumSubSounds(System.Int32& numsubsounds)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getNumTags(System.Int32& numtags, System.Int32& numtagsupdated)
		. = 10
		. = 22
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getTag(System.String name, System.Int32 index, FMOD.TAG& tag)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(name) //(String s)

		if (byteArray != 0)
		endif
        
		ulong local16 = 0
		ulong local17 = 0
		tag.type = local17
		tag.data = local17

		if (freeHelper == 0)
            goto INSN_182FFF751
        endif

		INSN_182FFF751:

		if (constant22 != 0)
            goto INSN_182FFF77B
        endif
		return local18
		throw new System.NullReferenceException()

		INSN_182FFF77B:



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getOpenState(FMOD.OPENSTATE& openstate, System.UInt32& percentbuffered, System.Boolean& starving, System.Boolean& diskbusy)
		System.Boolean local16 =  != 0
		starving.m_value = local16
		System.Boolean local17 =  != 0
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT readData(System.IntPtr buffer, System.UInt32 length, System.UInt32& read)
		. = 10
		. = 20
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT seekData(System.UInt32 pcm)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT setSoundGroup(FMOD.SoundGroup soundgroup)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getSoundGroup(FMOD.SoundGroup& soundgroup)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getNumSyncPoints(System.Int32& numsyncpoints)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getSyncPoint(System.Int32 index, System.IntPtr& point)
		. = 10
		. = 24
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getSyncPointInfo(System.IntPtr point, System.String& name, System.Int32 namelen, System.UInt32& offset, FMOD.TIMEUNIT offsettype)
		ulong local7 = 0

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(namelen) //(Int32 cb)

		FMOD.RESULT rESULT = FMOD.Sound.FMOD5_Sound_GetSyncPointInfo()
		System.Int32 local13 = rESULT.value__
		ulong local14 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()
		point = intPtr

		System.String string = freeHelper.stringFromNative(point) //(IntPtr nativePtr)
		name. = string

		if (freeHelper != 0)
		endif
        

		if (constant18 != 0)
            goto INSN_182FFF452
        endif

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)
		System.Int32 local20 = rESULT.value__
		return local20
		throw new System.NullReferenceException()

		INSN_182FFF452:



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getSyncPointInfo(System.IntPtr point, System.UInt32& offset, FMOD.TIMEUNIT offsettype)
		System.UInt32 local4 = offsettype.value__

		FMOD.RESULT rESULT = FMOD.Sound.FMOD5_Sound_GetSyncPointInfo()
		return rESULT



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT addSyncPoint(System.UInt32 offset, FMOD.TIMEUNIT offsettype, System.String name, System.IntPtr& point)
		System.UInt32 local6 = offsettype.value__
		ulong local7 = 0
		ulong local8 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(name) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_182FFE35E
        endif

		INSN_182FFE35E:

		if (constant19 != 0)
            goto INSN_182FFE37B
        endif
		return local20
		throw new System.NullReferenceException()

		INSN_182FFE37B:



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT deleteSyncPoint(System.IntPtr point)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT setMode(FMOD.MODE mode)
		System.UInt32 local2 = mode.value__
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getMode(FMOD.MODE& mode)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT setLoopCount(System.Int32 loopcount)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getLoopCount(System.Int32& loopcount)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT setLoopPoints(System.UInt32 loopstart, FMOD.TIMEUNIT loopstarttype, System.UInt32 loopend, FMOD.TIMEUNIT loopendtype)
		System.UInt32 local5 = loopstarttype.value__
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getLoopPoints(System.UInt32& loopstart, FMOD.TIMEUNIT loopstarttype, System.UInt32& loopend, FMOD.TIMEUNIT loopendtype)
		System.UInt32 local5 = loopstarttype.value__
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getMusicNumChannels(System.Int32& numchannels)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT setMusicChannelVolume(System.Int32 channel, System.Single volume)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getMusicChannelVolume(System.Int32 channel, System.Single& volume)
		. = 10
		. = 33
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT setMusicSpeed(System.Single speed)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getMusicSpeed(System.Single& speed)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT setUserData(System.IntPtr userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	FMOD.RESULT getUserData(System.IntPtr& userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_Release(System.IntPtr sound)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetSystemObject(System.IntPtr sound, System.IntPtr& system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_Lock(System.IntPtr sound, System.UInt32 offset, System.UInt32 length, System.IntPtr& ptr1, System.IntPtr& ptr2, System.UInt32& len1, System.UInt32& len2)
		. = 10
		. = 16
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_Unlock(System.IntPtr sound, System.IntPtr ptr1, System.IntPtr ptr2, System.UInt32 len1, System.UInt32 len2)
		. = 10
		. = 18
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_SetDefaults(System.IntPtr sound, System.Single frequency, System.Int32 priority)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetDefaults(System.IntPtr sound, System.Single& frequency, System.Int32& priority)
		. = 10
		. = 23
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_Set3DMinMaxDistance(System.IntPtr sound, System.Single min, System.Single max)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_Get3DMinMaxDistance(System.IntPtr sound, System.Single& min, System.Single& max)
		. = 10
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_Set3DConeSettings(System.IntPtr sound, System.Single insideconeangle, System.Single outsideconeangle, System.Single outsidevolume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_Get3DConeSettings(System.IntPtr sound, System.Single& insideconeangle, System.Single& outsideconeangle, System.Single& outsidevolume)
		. = 10
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_Set3DCustomRolloff(System.IntPtr sound, FMOD.VECTOR& points, System.Int32 numpoints)
		. = 10
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_Get3DCustomRolloff(System.IntPtr sound, System.IntPtr& points, System.Int32& numpoints)
		. = 10
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetSubSound(System.IntPtr sound, System.Int32 index, System.IntPtr& subsound)
		. = 10
		. = 23
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetSubSoundParent(System.IntPtr sound, System.IntPtr& parentsound)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetName(System.IntPtr sound, System.IntPtr name, System.Int32 namelen)
		. = 10
		. = 19
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetLength(System.IntPtr sound, System.UInt32& length, FMOD.TIMEUNIT lengthtype)
		System.UInt32 local3 = lengthtype.value__
		. = 10
		. = 21
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetFormat(System.IntPtr sound, FMOD.SOUND_TYPE& type, FMOD.SOUND_FORMAT& format, System.Int32& channels, System.Int32& bits)
		. = 10
		. = 21
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetNumSubSounds(System.IntPtr sound, System.Int32& numsubsounds)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetNumTags(System.IntPtr sound, System.Int32& numtags, System.Int32& numtagsupdated)
		. = 10
		. = 22
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetTag(System.IntPtr sound, System.Byte[] name, System.Int32 index, FMOD.TAG& tag)
		. = 10
		. = 18
		. = 2
		. = 28
		ulong local5 = 0
		ulong local6 = 0
		tag.type = local6
		tag.data = local6
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetOpenState(System.IntPtr sound, FMOD.OPENSTATE& openstate, System.UInt32& percentbuffered, System.Boolean& starving, System.Boolean& diskbusy)
		. = 10
		. = 24
		System.Boolean local12 =  != 0
		starving.m_value = local12
		System.Boolean local13 =  != 0
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_ReadData(System.IntPtr sound, System.IntPtr buffer, System.UInt32 length, System.UInt32& read)
		. = 10
		. = 20
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_SeekData(System.IntPtr sound, System.UInt32 pcm)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_SetSoundGroup(System.IntPtr sound, System.IntPtr soundgroup)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetSoundGroup(System.IntPtr sound, System.IntPtr& soundgroup)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetNumSyncPoints(System.IntPtr sound, System.Int32& numsyncpoints)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetSyncPoint(System.IntPtr sound, System.Int32 index, System.IntPtr& point)
		. = 10
		. = 24
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetSyncPointInfo(System.IntPtr sound, System.IntPtr point, System.IntPtr name, System.Int32 namelen, System.UInt32& offset, FMOD.TIMEUNIT offsettype)
		. = 10
		. = 28
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_AddSyncPoint(System.IntPtr sound, System.UInt32 offset, FMOD.TIMEUNIT offsettype, System.Byte[] name, System.IntPtr& point)
		System.UInt32 local6 = offsettype.value__
		. = 10
		. = 24
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_DeleteSyncPoint(System.IntPtr sound, System.IntPtr point)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_SetMode(System.IntPtr sound, FMOD.MODE mode)
		System.UInt32 local2 = mode.value__
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetMode(System.IntPtr sound, FMOD.MODE& mode)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_SetLoopCount(System.IntPtr sound, System.Int32 loopcount)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetLoopCount(System.IntPtr sound, System.Int32& loopcount)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_SetLoopPoints(System.IntPtr sound, System.UInt32 loopstart, FMOD.TIMEUNIT loopstarttype, System.UInt32 loopend, FMOD.TIMEUNIT loopendtype)
		System.UInt32 local5 = loopstarttype.value__
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetLoopPoints(System.IntPtr sound, System.UInt32& loopstart, FMOD.TIMEUNIT loopstarttype, System.UInt32& loopend, FMOD.TIMEUNIT loopendtype)
		System.UInt32 local5 = loopstarttype.value__
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetMusicNumChannels(System.IntPtr sound, System.Int32& numchannels)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_SetMusicChannelVolume(System.IntPtr sound, System.Int32 channel, System.Single volume)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetMusicChannelVolume(System.IntPtr sound, System.Int32 channel, System.Single& volume)
		. = 10
		. = 33
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_SetMusicSpeed(System.IntPtr sound, System.Single speed)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetMusicSpeed(System.IntPtr sound, System.Single& speed)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_SetUserData(System.IntPtr sound, System.IntPtr userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	static FMOD.RESULT FMOD5_Sound_GetUserData(System.IntPtr sound, System.IntPtr& userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	System.Void .ctor(System.IntPtr ptr)
		this.handle = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	System.Boolean hasHandle()

		[instruction error - managed method being called is null]
		return IntPtr



	Generated Pseudocode:

	Declaring Type: FMOD.Sound
	System.Void clearHandle()
		return
		return


