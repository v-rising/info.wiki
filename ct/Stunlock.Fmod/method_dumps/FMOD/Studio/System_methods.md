Type: System


	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT create(FMOD.Studio.System& system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT setAdvancedSettings(FMOD.Studio.ADVANCEDSETTINGS settings)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ADVANCEDSETTINGS' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf(typeFromHandle) //(Type t)
		settings.cbsize = int32
		return constant22



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT setAdvancedSettings(FMOD.Studio.ADVANCEDSETTINGS settings, System.String encryptionKey)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		if (encryptionKey != 0)

		    System.Byte[] byteArray = freeHelper.byteFromStringUTF8(encryptionKey) //(String s)
		    System.Int32 3 = 3

		    System.Runtime.InteropServices.GCHandle gCHandle = System.Runtime.InteropServices.GCHandle.Alloc(byteArray, 3) //(Object value, GCHandleType type)
		    freeHelper.gcHandle = gCHandle

		    System.IntPtr intPtr = .AddrOfPinnedObject()
		else
		endif
        
		settings.encryptionkey = local3
		System.Int32 idlesampledatapoolsize = settings.idlesampledatapoolsize

		FMOD.RESULT rESULT = this.setAdvancedSettings()
		System.Int32 local16 = rESULT.value__

		if (freeHelper == 0)
            goto INSN_185E8DF8D
        endif

		INSN_185E8DF8D:

		if (constant18 != 0)
            goto INSN_185E8DFB3
        endif
		System.Int32 local18 = rESULT.value__
		return local18
		throw new System.NullReferenceException()

		INSN_185E8DFB3:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getAdvancedSettings(FMOD.Studio.ADVANCEDSETTINGS& settings)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ADVANCEDSETTINGS' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf(typeFromHandle) //(Type t)
		settings.cbsize = int32
		return constant22



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT initialize(System.Int32 maxchannels, FMOD.Studio.INITFLAGS studioflags, FMOD.INITFLAGS flags, System.IntPtr extradriverdata)
		System.UInt32 local5 = flags.value__
		System.UInt32 local6 = studioflags.value__
		. = 10
		. = 29
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT release()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT update()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getCoreSystem(FMOD.System& coresystem)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getEvent(System.String path, FMOD.Studio.EventDescription& _event)
		ulong local4 = 0
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(path) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_185E8C11D
        endif

		INSN_185E8C11D:

		if (constant18 != 0)
            goto INSN_185E8C13F
        endif
		return local16
		throw new System.NullReferenceException()

		INSN_185E8C13F:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getBus(System.String path, FMOD.Studio.Bus& bus)
		ulong local4 = 0
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(path) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_185E8BDDD
        endif

		INSN_185E8BDDD:

		if (constant18 != 0)
            goto INSN_185E8BDFF
        endif
		return local16
		throw new System.NullReferenceException()

		INSN_185E8BDFF:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getVCA(System.String path, FMOD.Studio.VCA& vca)
		ulong local4 = 0
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(path) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_185E8D0FD
        endif

		INSN_185E8D0FD:

		if (constant18 != 0)
            goto INSN_185E8D11F
        endif
		return local16
		throw new System.NullReferenceException()

		INSN_185E8D11F:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getBank(System.String path, FMOD.Studio.Bank& bank)
		ulong local4 = 0
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(path) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_185E8BB2D
        endif

		INSN_185E8BB2D:

		if (constant18 != 0)
            goto INSN_185E8BB4F
        endif
		return local16
		throw new System.NullReferenceException()

		INSN_185E8BB4F:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getEventByID(System.Guid id, FMOD.Studio.EventDescription& _event)
		. = 10
		. = 31
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getBusByID(System.Guid id, FMOD.Studio.Bus& bus)
		. = 10
		. = 29
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getVCAByID(System.Guid id, FMOD.Studio.VCA& vca)
		. = 10
		. = 29
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getBankByID(System.Guid id, FMOD.Studio.Bank& bank)
		. = 10
		. = 30
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getSoundInfo(System.String key, FMOD.Studio.SOUND_INFO& info)
		ulong local4 = 0
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(key) //(String s)

		if (byteArray != 0)
		endif
        
		info.name_or_data = 
		info.exinfo = 
		info.exinfo.defaultfrequency = 
		info.exinfo.numsubsounds = 
		info.exinfo.inclusionlistnum = 
		info.exinfo.pcmsetposcallback = 
		info.exinfo.dlsname = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 0

		if (freeHelper == 0)
            goto INSN_185E8CE43
        endif

		INSN_185E8CE43:

		if (constant29 != 0)
            goto INSN_185E8CE6D
        endif
		return local19
		throw new System.NullReferenceException()

		INSN_185E8CE6D:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getParameterDescriptionByName(System.String name, FMOD.Studio.PARAMETER_DESCRIPTION& parameter)
		ulong local4 = 0
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(name) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_185E8C97D
        endif

		INSN_185E8C97D:

		if (constant18 != 0)
            goto INSN_185E8C99F
        endif
		return local16
		throw new System.NullReferenceException()

		INSN_185E8C99F:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getParameterDescriptionByID(FMOD.Studio.PARAMETER_ID id, FMOD.Studio.PARAMETER_DESCRIPTION& parameter)
		. = 10
		. = 46
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getParameterByID(FMOD.Studio.PARAMETER_ID id, System.Single& value)
		ulong local3 = 0
		. = 10
		. = 35
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getParameterByID(FMOD.Studio.PARAMETER_ID id, System.Single& value, System.Single& finalvalue)
		. = 10
		. = 35
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT setParameterByID(FMOD.Studio.PARAMETER_ID id, System.Single value, System.Boolean ignoreseekspeed)
		. = 10
		. = 35
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT setParametersByIDs(FMOD.Studio.PARAMETER_ID[] ids, System.Single[] values, System.Int32 count, System.Boolean ignoreseekspeed)
		. = 10
		. = 37
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getParameterByName(System.String name, System.Single& value)
		ulong local3 = 0

		FMOD.RESULT parameterByName = this.getParameterByName(name, value, local3) //(String name, Single& value, Single& finalvalue)
		return parameterByName



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getParameterByName(System.String name, System.Single& value, System.Single& finalvalue)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(name) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_185E8C725
        endif

		INSN_185E8C725:

		if (constant18 != 0)
            goto INSN_185E8C74C
        endif
		return local16
		throw new System.NullReferenceException()

		INSN_185E8C74C:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT setParameterByName(System.String name, System.Single value, System.Boolean ignoreseekspeed)
		ulong local5 = 0
		ulong local6 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(name) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_185E8E62D
        endif

		INSN_185E8E62D:

		if (constant18 != 0)
            goto INSN_185E8E657
        endif
		return local17
		throw new System.NullReferenceException()

		INSN_185E8E657:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT lookupID(System.String path, System.Guid& id)
		ulong local4 = 0
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(path) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_185E8DA4D
        endif

		INSN_185E8DA4D:

		if (constant18 != 0)
            goto INSN_185E8DA6F
        endif
		return local16
		throw new System.NullReferenceException()

		INSN_185E8DA6F:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT lookupPath(System.Guid id, System.String& path)
		ulong local4 = 0
		path. = local4
		ulong local6 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(256) //(Int32 cb)

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)

		System.IntPtr intPtr2 = System.Runtime.InteropServices.Marshal.AllocHGlobal(local4) //(Int32 cb)
		intPtr = intPtr2

		System.String string = freeHelper.stringFromNative(intPtr) //(IntPtr nativePtr)
		path. = string

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)

		if (freeHelper != 0)
		endif
        

		if (local4 != 0)
            goto INSN_185E8DD3B
        endif
		return local32

		INSN_185E8DD3B:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getNumListeners(System.Int32& numlisteners)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT setNumListeners(System.Int32 numlisteners)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getListenerAttributes(System.Int32 listener, FMOD.ATTRIBUTES_3D& attributes)
		return constant9



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getListenerAttributes(System.Int32 listener, FMOD.ATTRIBUTES_3D& attributes, FMOD.VECTOR& attenuationposition)
		. = 10
		. = 40
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT setListenerAttributes(System.Int32 listener, FMOD.ATTRIBUTES_3D attributes)
		return constant9



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT setListenerAttributes(System.Int32 listener, FMOD.ATTRIBUTES_3D attributes, FMOD.VECTOR attenuationposition)
		. = 10
		. = 40
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getListenerWeight(System.Int32 listener, System.Single& weight)
		. = 10
		. = 36
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT setListenerWeight(System.Int32 listener, System.Single weight)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT loadBankFile(System.String filename, FMOD.Studio.LOAD_BANK_FLAGS flags, FMOD.Studio.Bank& bank)
		. = 18446744073709551614
		System.UInt32 local4 = flags.value__
		ulong local5 = 0
		ulong local6 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(filename) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_185E8D625
        endif

		INSN_185E8D625:

		if (constant18 != 0)
            goto INSN_185E8D64C
        endif
		return local17
		throw new System.NullReferenceException()

		INSN_185E8D64C:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT loadBankMemory(System.Byte[] buffer, FMOD.Studio.LOAD_BANK_FLAGS flags, FMOD.Studio.Bank& bank)
		. = 0
		System.UInt32 local4 = flags.value__
		System.Int32 3 = 3

		System.Runtime.InteropServices.GCHandle gCHandle = System.Runtime.InteropServices.GCHandle.Alloc(buffer, 3) //(Object value, GCHandleType type)

		System.IntPtr intPtr = .AddrOfPinnedObject()
		System.Int32 length = buffer.Length

		.Free()
		return constant9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT loadBankCustom(FMOD.Studio.BANK_INFO info, FMOD.Studio.LOAD_BANK_FLAGS flags, FMOD.Studio.Bank& bank)
		System.UInt32 local4 = flags.value__
		System.Int32 userdatalength = info.userdatalength
		FMOD.FILE_CLOSE_CALLBACK closecallback = info.closecallback

		System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf<FMOD.Studio.BANK_INFO>()
		info.size = int32
		ulong local9 = 0
		info.size = constant7
		info.userdatalength = userdatalength
		info.closecallback = constant7
		return local9



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT unloadAll()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT flushCommands()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT flushSampleLoading()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT startCommandCapture(System.String filename, FMOD.Studio.COMMANDCAPTURE_FLAGS flags)
		System.UInt32 local4 = flags.value__
		ulong local5 = 0
		ulong local6 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(filename) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_185E8E91D
        endif

		INSN_185E8E91D:

		if (constant18 != 0)
            goto INSN_185E8E93F
        endif
		return local17
		throw new System.NullReferenceException()

		INSN_185E8E93F:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT stopCommandCapture()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT loadCommandReplay(System.String filename, FMOD.Studio.COMMANDREPLAY_FLAGS flags, FMOD.Studio.CommandReplay& replay)
		. = 18446744073709551614
		System.UInt32 local4 = flags.value__
		ulong local5 = 0
		ulong local6 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(filename) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_185E8D8C5
        endif

		INSN_185E8D8C5:

		if (constant18 != 0)
            goto INSN_185E8D8EC
        endif
		return local17
		throw new System.NullReferenceException()

		INSN_185E8D8EC:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getBankCount(System.Int32& count)

		FMOD.RESULT rESULT = FMOD.Studio.System.FMOD_Studio_System_GetBankCount()
		return rESULT



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getBankList(FMOD.Studio.Bank[]& array)
		ulong local2 = 0
		ulong local3 = 0
		array.handle = local2

		if (local3 != 0)
		    System.IntPtr[] local4 = new System.IntPtr[local3]

		    if (local4 != 0)
		    endif
            
		    FMOD.Studio.Bank[] local5 = new FMOD.Studio.Bank[local2]
		    array.handle = local5

		    if ( <= local2)
                goto INSN_185E8B9A1
            endif
		    System.IntPtr intPtr = local4[local2]
		    local2 += 1
		else
		    ulong local7 = 0
		    FMOD.Studio.Bank[] local8 = new FMOD.Studio.Bank[local7]
		    array.handle = local8
		endif
        
		ulong local9 = 0
		return local9
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getParameterDescriptionCount(System.Int32& count)

		FMOD.RESULT rESULT = FMOD.Studio.System.FMOD_Studio_System_GetParameterDescriptionCount()
		return rESULT



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getParameterDescriptionList(FMOD.Studio.PARAMETER_DESCRIPTION[]& array)
		ulong local2 = 0
		ulong local3 = 0
		array.name = local2

		if (local3 != 0)
		    FMOD.Studio.PARAMETER_DESCRIPTION[] local4 = new FMOD.Studio.PARAMETER_DESCRIPTION[local3]

		    if (local4 != 0)
		        System.Int32 length = local4.Length
		    endif
            

		    if (local2 == 0)
                goto INSN_185E8CB99
            endif
		    System.Int32 length2 = local4.Length

		    if (length2 <= 0)
                goto INSN_185E8CB99
            endif
		    local4 -= local2
		    local2 += 1
		    System.Int32 40 = 40
		    local4[536870907] = constant23
		    local4.id = 

		    INSN_185E8CB99:

		    if (length2 == )
                goto INSN_185E8CBBD
            endif

		    System.Array.Resize<FMOD.Studio.PARAMETER_DESCRIPTION>(local2, length2) //(T[]& array, Int32 newSize)

		    INSN_185E8CBBD:
		    array.name = length2
		    return constant16
		endif
        
		ulong local8 = 0
		FMOD.Studio.PARAMETER_DESCRIPTION[] local9 = new FMOD.Studio.PARAMETER_DESCRIPTION[local8]
		array.name = local9
		ulong local10 = 0
		return local10



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getCPUUsage(FMOD.Studio.CPU_USAGE& usage)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getBufferUsage(FMOD.Studio.BUFFER_USAGE& usage)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT resetBufferUsage()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT setCallback(FMOD.Studio.SYSTEM_CALLBACK callback, FMOD.Studio.SYSTEM_CALLBACK_TYPE callbackmask)
		System.UInt32 local3 = callbackmask.value__
		. = 10
		. = 30
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getUserData(System.IntPtr& userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT setUserData(System.IntPtr userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	FMOD.RESULT getMemoryUsage(FMOD.Studio.MEMORY_USAGE& memoryusage)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_Create(System.IntPtr& system, System.UInt32 headerversion)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static System.Boolean FMOD_Studio_System_IsValid(System.IntPtr system)
		System.Boolean local9 = constant5 != 0
		return local9



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_SetAdvancedSettings(System.IntPtr system, FMOD.Studio.ADVANCEDSETTINGS& settings)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetAdvancedSettings(System.IntPtr system, FMOD.Studio.ADVANCEDSETTINGS& settings)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_Initialize(System.IntPtr system, System.Int32 maxchannels, FMOD.Studio.INITFLAGS studioflags, FMOD.INITFLAGS flags, System.IntPtr extradriverdata)
		System.UInt32 local5 = flags.value__
		System.UInt32 local6 = studioflags.value__
		. = 10
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_Release(System.IntPtr system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_Update(System.IntPtr system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetCoreSystem(System.IntPtr system, System.IntPtr& coresystem)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetEvent(System.IntPtr system, System.Byte[] path, System.IntPtr& _event)
		ulong local3 = 0
		. = 10
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetBus(System.IntPtr system, System.Byte[] path, System.IntPtr& bus)
		ulong local3 = 0
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetVCA(System.IntPtr system, System.Byte[] path, System.IntPtr& vca)
		ulong local3 = 0
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetBank(System.IntPtr system, System.Byte[] path, System.IntPtr& bank)
		ulong local3 = 0
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetEventByID(System.IntPtr system, System.Guid& id, System.IntPtr& _event)
		. = 10
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetBusByID(System.IntPtr system, System.Guid& id, System.IntPtr& bus)
		. = 10
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetVCAByID(System.IntPtr system, System.Guid& id, System.IntPtr& vca)
		. = 10
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetBankByID(System.IntPtr system, System.Guid& id, System.IntPtr& bank)
		. = 10
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetSoundInfo(System.IntPtr system, System.Byte[] key, FMOD.Studio.SOUND_INFO& info)
		ulong local3 = 0
		info.name_or_data = 
		info.exinfo = 
		info.exinfo.defaultfrequency = 
		info.exinfo.numsubsounds = 
		info.exinfo.inclusionlistnum = 
		info.exinfo.pcmsetposcallback = 
		info.exinfo.dlsname = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 
		info.exinfo.suggestedsoundtype = 0
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetParameterDescriptionByName(System.IntPtr system, System.Byte[] name, FMOD.Studio.PARAMETER_DESCRIPTION& parameter)
		ulong local3 = 0
		. = 10
		. = 48
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetParameterDescriptionByID(System.IntPtr system, FMOD.Studio.PARAMETER_ID id, FMOD.Studio.PARAMETER_DESCRIPTION& parameter)
		. = 10
		. = 46
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetParameterByID(System.IntPtr system, FMOD.Studio.PARAMETER_ID id, System.Single& value, System.Single& finalvalue)
		. = 10
		. = 35
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_SetParameterByID(System.IntPtr system, FMOD.Studio.PARAMETER_ID id, System.Single value, System.Boolean ignoreseekspeed)
		. = 10
		. = 35
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_SetParametersByIDs(System.IntPtr system, FMOD.Studio.PARAMETER_ID[] ids, System.Single[] values, System.Int32 count, System.Boolean ignoreseekspeed)
		. = 10
		. = 37
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetParameterByName(System.IntPtr system, System.Byte[] name, System.Single& value, System.Single& finalvalue)
		. = 10
		. = 37
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_SetParameterByName(System.IntPtr system, System.Byte[] name, System.Single value, System.Boolean ignoreseekspeed)
		ulong local4 = 0
		. = 10
		. = 37
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_LookupID(System.IntPtr system, System.Byte[] path, System.Guid& id)
		ulong local3 = 0
		. = 10
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_LookupPath(System.IntPtr system, System.Guid& id, System.IntPtr path, System.Int32 size, System.Int32& retrieved)
		. = 10
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetNumListeners(System.IntPtr system, System.Int32& numlisteners)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_SetNumListeners(System.IntPtr system, System.Int32 numlisteners)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetListenerAttributes(System.IntPtr system, System.Int32 listener, FMOD.ATTRIBUTES_3D& attributes, System.IntPtr zero)
		. = 10
		. = 40
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetListenerAttributes(System.IntPtr system, System.Int32 listener, FMOD.ATTRIBUTES_3D& attributes, FMOD.VECTOR& attenuationposition)
		. = 10
		. = 40
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_SetListenerAttributes(System.IntPtr system, System.Int32 listener, FMOD.ATTRIBUTES_3D& attributes, System.IntPtr zero)
		. = 10
		. = 40
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_SetListenerAttributes(System.IntPtr system, System.Int32 listener, FMOD.ATTRIBUTES_3D& attributes, FMOD.VECTOR& attenuationposition)
		. = 10
		. = 40
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetListenerWeight(System.IntPtr system, System.Int32 listener, System.Single& weight)
		. = 10
		. = 36
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_SetListenerWeight(System.IntPtr system, System.Int32 listener, System.Single weight)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_LoadBankFile(System.IntPtr system, System.Byte[] filename, FMOD.Studio.LOAD_BANK_FLAGS flags, System.IntPtr& bank)
		System.UInt32 local5 = flags.value__
		. = 10
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_LoadBankMemory(System.IntPtr system, System.IntPtr buffer, System.Int32 length, FMOD.Studio.LOAD_MEMORY_MODE mode, FMOD.Studio.LOAD_BANK_FLAGS flags, System.IntPtr& bank)
		System.Int32 local6 = mode.value__
		. = 10
		. = 33
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_LoadBankCustom(System.IntPtr system, FMOD.Studio.BANK_INFO& info, FMOD.Studio.LOAD_BANK_FLAGS flags, System.IntPtr& bank)
		System.UInt32 local4 = flags.value__
		ulong local5 = 0
		info.size = 
		info.userdatalength = 
		info.closecallback = 
		return local5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_UnloadAll(System.IntPtr system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_FlushCommands(System.IntPtr system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_FlushSampleLoading(System.IntPtr system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_StartCommandCapture(System.IntPtr system, System.Byte[] filename, FMOD.Studio.COMMANDCAPTURE_FLAGS flags)
		ulong local3 = 0
		System.UInt32 local4 = flags.value__
		. = 10
		. = 38
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_StopCommandCapture(System.IntPtr system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_LoadCommandReplay(System.IntPtr system, System.Byte[] filename, FMOD.Studio.COMMANDREPLAY_FLAGS flags, System.IntPtr& replay)
		System.UInt32 local5 = flags.value__
		. = 10
		. = 36
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetBankCount(System.IntPtr system, System.Int32& count)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetBankList(System.IntPtr system, System.IntPtr[] array, System.Int32 capacity, System.Int32& count)
		. = 10
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetParameterDescriptionCount(System.IntPtr system, System.Int32& count)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetParameterDescriptionList(System.IntPtr system, FMOD.Studio.PARAMETER_DESCRIPTION[] array, System.Int32 capacity, System.Int32& count)
		ulong local4 = 0
		. = 10
		. = 46

		if (array != 0)
		    System.Int32 length = array.Length
		endif
        

		if (local4 == 0)
            goto INSN_185E8A0A6
        endif
		System.Int32 length2 = array.Length

		if (length2 <= 0)
            goto INSN_185E8A0A6
        endif
		array -= local4
		local4 += 1
		System.Int32 40 = 40
		array[536870907] = constant9
		array.id = 

		INSN_185E8A0A6:
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetCPUUsage(System.IntPtr system, FMOD.Studio.CPU_USAGE& usage)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetBufferUsage(System.IntPtr system, FMOD.Studio.BUFFER_USAGE& usage)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_ResetBufferUsage(System.IntPtr system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_SetCallback(System.IntPtr system, FMOD.Studio.SYSTEM_CALLBACK callback, FMOD.Studio.SYSTEM_CALLBACK_TYPE callbackmask)
		System.UInt32 local3 = callbackmask.value__
		. = 10
		. = 30

		system.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetUserData(System.IntPtr system, System.IntPtr& userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_SetUserData(System.IntPtr system, System.IntPtr userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	static FMOD.RESULT FMOD_Studio_System_GetMemoryUsage(System.IntPtr system, FMOD.Studio.MEMORY_USAGE& memoryusage)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	System.Void .ctor(System.IntPtr ptr)
		this.handle = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	System.Boolean hasHandle()

		[instruction error - managed method being called is null]
		return IntPtr



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	System.Void clearHandle()
		return
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.System
	System.Boolean isValid()

		[instruction error - managed method being called is null]

		if (IntPtr == 0)
		    return IntPtr
		endif
        
		System.Boolean local11 = constant11 != 0
		return local11


