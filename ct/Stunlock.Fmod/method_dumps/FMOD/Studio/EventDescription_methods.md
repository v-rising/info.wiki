Type: EventDescription


	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getID(System.Guid& id)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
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
            goto INSN_182FEFC44
        endif
		return local29

		INSN_182FEFC44:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getParameterDescriptionCount(System.Int32& count)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getParameterDescriptionByIndex(System.Int32 index, FMOD.Studio.PARAMETER_DESCRIPTION& parameter)
		. = 10
		. = 59
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getParameterDescriptionByName(System.String name, FMOD.Studio.PARAMETER_DESCRIPTION& parameter)
		ulong local4 = 0
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(name) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_182FEF8DD
        endif

		INSN_182FEF8DD:

		if (constant18 != 0)
            goto INSN_182FEF8FF
        endif
		return local16
		throw new System.NullReferenceException()

		INSN_182FEF8FF:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getParameterDescriptionByID(FMOD.Studio.PARAMETER_ID id, FMOD.Studio.PARAMETER_DESCRIPTION& parameter)
		. = 10
		. = 56
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getUserPropertyCount(System.Int32& count)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getUserPropertyByIndex(System.Int32 index, FMOD.Studio.USER_PROPERTY& property)
		. = 10
		. = 51
		ulong local7 = 0
		ulong local8 = 0
		property.name = local8
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getUserProperty(System.String name, FMOD.Studio.USER_PROPERTY& property)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(name) //(String s)

		if (byteArray != 0)
		endif
        
		ulong local15 = 0
		ulong local16 = 0
		property.name = local16

		if (freeHelper == 0)
            goto INSN_182FF0135
        endif

		INSN_182FF0135:

		if (constant22 != 0)
            goto INSN_182FF015A
        endif
		return local17
		throw new System.NullReferenceException()

		INSN_182FF015A:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getLength(System.Int32& length)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getMinimumDistance(System.Single& distance)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getMaximumDistance(System.Single& distance)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getSoundSize(System.Single& size)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT isSnapshot(System.Boolean& snapshot)
		System.Boolean local11 =  != 0
		snapshot.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT isOneshot(System.Boolean& oneshot)
		System.Boolean local11 =  != 0
		oneshot.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT isStream(System.Boolean& isStream)
		System.Boolean local11 =  != 0
		isStream.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT is3D(System.Boolean& is3D)
		System.Boolean local11 =  != 0
		is3D.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT hasCue(System.Boolean& cue)
		System.Boolean local11 =  != 0
		cue.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT createInstance(FMOD.Studio.EventInstance& instance)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getInstanceCount(System.Int32& count)

		FMOD.RESULT rESULT = FMOD.Studio.EventDescription.FMOD_Studio_EventDescription_GetInstanceCount()
		return rESULT



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getInstanceList(FMOD.Studio.EventInstance[]& array)
		ulong local2 = 0
		ulong local3 = 0
		array.handle = local2

		if (local3 != 0)
		    System.IntPtr[] local4 = new System.IntPtr[local3]

		    if (local4 != 0)
		    endif
            
		    FMOD.Studio.EventInstance[] local5 = new FMOD.Studio.EventInstance[local2]
		    array.handle = local5

		    if ( <= local2)
                goto INSN_182FEF461
            endif
		    System.IntPtr intPtr = local4[local2]
		    local2 += 1
		else
		    ulong local7 = 0
		    FMOD.Studio.EventInstance[] local8 = new FMOD.Studio.EventInstance[local7]
		    array.handle = local8
		endif
        
		ulong local9 = 0
		return local9
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT loadSampleData()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT unloadSampleData()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getSampleLoadingState(FMOD.Studio.LOADING_STATE& state)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT releaseAllInstances()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT setCallback(FMOD.Studio.EVENT_CALLBACK callback, FMOD.Studio.EVENT_CALLBACK_TYPE callbackmask)
		System.UInt32 local3 = callbackmask.value__
		. = 10
		. = 40
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT getUserData(System.IntPtr& userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	FMOD.RESULT setUserData(System.IntPtr userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static System.Boolean FMOD_Studio_EventDescription_IsValid(System.IntPtr eventdescription)
		System.Boolean local9 = constant5 != 0
		return local9



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetID(System.IntPtr eventdescription, System.Guid& id)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetPath(System.IntPtr eventdescription, System.IntPtr path, System.Int32 size, System.Int32& retrieved)
		. = 10
		. = 36
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetParameterDescriptionCount(System.IntPtr eventdescription, System.Int32& count)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetParameterDescriptionByIndex(System.IntPtr eventdescription, System.Int32 index, FMOD.Studio.PARAMETER_DESCRIPTION& parameter)
		. = 10
		. = 59
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetParameterDescriptionByName(System.IntPtr eventdescription, System.Byte[] name, FMOD.Studio.PARAMETER_DESCRIPTION& parameter)
		ulong local3 = 0
		. = 10
		. = 58
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetParameterDescriptionByID(System.IntPtr eventdescription, FMOD.Studio.PARAMETER_ID id, FMOD.Studio.PARAMETER_DESCRIPTION& parameter)
		. = 10
		. = 56
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetUserPropertyCount(System.IntPtr eventdescription, System.Int32& count)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetUserPropertyByIndex(System.IntPtr eventdescription, System.Int32 index, FMOD.Studio.USER_PROPERTY& property)
		. = 10
		. = 51
		ulong local7 = 0
		ulong local8 = 0
		property.name = local8
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetUserProperty(System.IntPtr eventdescription, System.Byte[] name, FMOD.Studio.USER_PROPERTY& property)
		ulong local3 = 0
		. = 10
		. = 44
		ulong local6 = 0
		ulong local7 = 0
		property.name = local7
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetLength(System.IntPtr eventdescription, System.Int32& length)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetMinimumDistance(System.IntPtr eventdescription, System.Single& distance)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetMaximumDistance(System.IntPtr eventdescription, System.Single& distance)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetSoundSize(System.IntPtr eventdescription, System.Single& size)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_IsSnapshot(System.IntPtr eventdescription, System.Boolean& snapshot)
		System.Boolean local11 =  != 0
		snapshot.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_IsOneshot(System.IntPtr eventdescription, System.Boolean& oneshot)
		System.Boolean local11 =  != 0
		oneshot.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_IsStream(System.IntPtr eventdescription, System.Boolean& isStream)
		System.Boolean local11 =  != 0
		isStream.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_Is3D(System.IntPtr eventdescription, System.Boolean& is3D)
		System.Boolean local11 =  != 0
		is3D.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_HasCue(System.IntPtr eventdescription, System.Boolean& cue)
		System.Boolean local11 =  != 0
		cue.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_CreateInstance(System.IntPtr eventdescription, System.IntPtr& instance)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetInstanceCount(System.IntPtr eventdescription, System.Int32& count)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetInstanceList(System.IntPtr eventdescription, System.IntPtr[] array, System.Int32 capacity, System.Int32& count)
		. = 10
		. = 44
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_LoadSampleData(System.IntPtr eventdescription)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_UnloadSampleData(System.IntPtr eventdescription)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetSampleLoadingState(System.IntPtr eventdescription, FMOD.Studio.LOADING_STATE& state)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_ReleaseAllInstances(System.IntPtr eventdescription)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_SetCallback(System.IntPtr eventdescription, FMOD.Studio.EVENT_CALLBACK callback, FMOD.Studio.EVENT_CALLBACK_TYPE callbackmask)
		System.UInt32 local3 = callbackmask.value__
		. = 10
		. = 40

		eventdescription.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_GetUserData(System.IntPtr eventdescription, System.IntPtr& userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	static FMOD.RESULT FMOD_Studio_EventDescription_SetUserData(System.IntPtr eventdescription, System.IntPtr userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	System.Void .ctor(System.IntPtr ptr)
		this.handle = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	System.Boolean hasHandle()

		[instruction error - managed method being called is null]
		return IntPtr



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	System.Void clearHandle()
		return
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EventDescription
	System.Boolean isValid()

		[instruction error - managed method being called is null]

		if (IntPtr == 0)
		    return IntPtr
		endif
        
		System.Boolean local11 = constant11 != 0
		return local11


