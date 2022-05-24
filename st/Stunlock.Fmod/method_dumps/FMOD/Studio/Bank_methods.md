Type: Bank


	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT getID(System.Guid& id)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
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
            goto INSN_1815B4944
        endif
		return local29

		INSN_1815B4944:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT unload()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT loadSampleData()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT unloadSampleData()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT getLoadingState(FMOD.Studio.LOADING_STATE& state)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT getSampleLoadingState(FMOD.Studio.LOADING_STATE& state)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT getStringCount(System.Int32& count)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT getStringInfo(System.Int32 index, System.Guid& id, System.String& path)
		ulong local5 = 0
		path. = local5
		System.Guid empty = System.Guid.Empty
		id._a = empty
		ulong local8 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(256) //(Int32 cb)

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)

		System.IntPtr intPtr2 = System.Runtime.InteropServices.Marshal.AllocHGlobal(local5) //(Int32 cb)
		intPtr = intPtr2

		System.String string = freeHelper.stringFromNative(intPtr) //(IntPtr nativePtr)
		path. = string

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)

		if (freeHelper != 0)
		endif
        

		if (constant52 != 0)
            goto INSN_1815B4D99
        endif
		return local35

		INSN_1815B4D99:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT getEventCount(System.Int32& count)

		FMOD.RESULT rESULT = FMOD.Studio.Bank.FMOD_Studio_Bank_GetEventCount()
		return rESULT



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT getEventList(FMOD.Studio.EventDescription[]& array)
		ulong local2 = 0
		ulong local3 = 0
		array.handle = local2

		if (local3 != 0)
		    System.IntPtr[] local4 = new System.IntPtr[local3]

		    if (local4 != 0)
		    endif
            
		    FMOD.Studio.EventDescription[] local5 = new FMOD.Studio.EventDescription[local2]
		    array.handle = local5

		    if ( <= local2)
                goto INSN_1815B4541
            endif
		    System.IntPtr intPtr = local4[local2]
		    local2 += 1
		else
		    ulong local7 = 0
		    FMOD.Studio.EventDescription[] local8 = new FMOD.Studio.EventDescription[local7]
		    array.handle = local8
		endif
        
		ulong local9 = 0
		return local9
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT getBusCount(System.Int32& count)

		FMOD.RESULT rESULT = FMOD.Studio.Bank.FMOD_Studio_Bank_GetBusCount()
		return rESULT



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT getBusList(FMOD.Studio.Bus[]& array)
		ulong local2 = 0
		ulong local3 = 0
		array.handle = local2

		if (local3 != 0)
		    System.IntPtr[] local4 = new System.IntPtr[local3]

		    if (local4 != 0)
		    endif
            
		    FMOD.Studio.Bus[] local5 = new FMOD.Studio.Bus[local2]
		    array.handle = local5

		    if ( <= local2)
                goto INSN_1815B4321
            endif
		    System.IntPtr intPtr = local4[local2]
		    local2 += 1
		else
		    ulong local7 = 0
		    FMOD.Studio.Bus[] local8 = new FMOD.Studio.Bus[local7]
		    array.handle = local8
		endif
        
		ulong local9 = 0
		return local9
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT getVCACount(System.Int32& count)

		FMOD.RESULT rESULT = FMOD.Studio.Bank.FMOD_Studio_Bank_GetVCACount()
		return rESULT



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT getVCAList(FMOD.Studio.VCA[]& array)
		ulong local2 = 0
		ulong local3 = 0
		array.handle = local2

		if (local3 != 0)
		    System.IntPtr[] local4 = new System.IntPtr[local3]

		    if (local4 != 0)
		    endif
            
		    FMOD.Studio.VCA[] local5 = new FMOD.Studio.VCA[local2]
		    array.handle = local5

		    if ( <= local2)
                goto INSN_1815B5021
            endif
		    System.IntPtr intPtr = local4[local2]
		    local2 += 1
		else
		    ulong local7 = 0
		    FMOD.Studio.VCA[] local8 = new FMOD.Studio.VCA[local7]
		    array.handle = local8
		endif
        
		ulong local9 = 0
		return local9
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT getUserData(System.IntPtr& userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	FMOD.RESULT setUserData(System.IntPtr userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static System.Boolean FMOD_Studio_Bank_IsValid(System.IntPtr bank)
		System.Boolean local9 = constant5 != 0
		return local9



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_GetID(System.IntPtr bank, System.Guid& id)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_GetPath(System.IntPtr bank, System.IntPtr path, System.Int32 size, System.Int32& retrieved)
		. = 10
		. = 24
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_Unload(System.IntPtr bank)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_LoadSampleData(System.IntPtr bank)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_UnloadSampleData(System.IntPtr bank)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_GetLoadingState(System.IntPtr bank, FMOD.Studio.LOADING_STATE& state)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_GetSampleLoadingState(System.IntPtr bank, FMOD.Studio.LOADING_STATE& state)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_GetStringCount(System.IntPtr bank, System.Int32& count)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_GetStringInfo(System.IntPtr bank, System.Int32 index, System.Guid& id, System.IntPtr path, System.Int32 size, System.Int32& retrieved)
		. = 10
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_GetEventCount(System.IntPtr bank, System.Int32& count)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_GetEventList(System.IntPtr bank, System.IntPtr[] array, System.Int32 capacity, System.Int32& count)
		. = 10
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_GetBusCount(System.IntPtr bank, System.Int32& count)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_GetBusList(System.IntPtr bank, System.IntPtr[] array, System.Int32 capacity, System.Int32& count)
		. = 10
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_GetVCACount(System.IntPtr bank, System.Int32& count)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_GetVCAList(System.IntPtr bank, System.IntPtr[] array, System.Int32 capacity, System.Int32& count)
		. = 10
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_GetUserData(System.IntPtr bank, System.IntPtr& userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	static FMOD.RESULT FMOD_Studio_Bank_SetUserData(System.IntPtr bank, System.IntPtr userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	System.Void .ctor(System.IntPtr ptr)
		this.handle = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	System.Boolean hasHandle()

		[instruction error - managed method being called is null]
		return IntPtr



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	System.Void clearHandle()
		return
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Bank
	System.Boolean isValid()

		[instruction error - managed method being called is null]

		if (IntPtr == 0)
		    return IntPtr
		endif
        
		System.Boolean local11 = constant11 != 0
		return local11


