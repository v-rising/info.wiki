Type: CommandReplay


	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT getSystem(FMOD.Studio.System& system)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT getLength(System.Single& length)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT getCommandCount(System.Int32& count)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT getCommandInfo(System.Int32 commandIndex, FMOD.Studio.COMMAND_INFO& info)
		. = 10
		. = 40
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT getCommandString(System.Int32 commandIndex, System.String& buffer)
		. = 18446744073709551614
		ulong local3 = 0
		buffer. = local3
		ulong local5 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()
		System.Int64 local7 = 256

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(local7) //(Int32 cb)

		FMOD.RESULT rESULT = FMOD.Studio.CommandReplay.FMOD_Studio_CommandReplay_GetCommandString()
		System.Int32 local11 = rESULT.value__

		while (local11 == 65)

		    System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)
		    local7 += local7

		    System.IntPtr intPtr2 = System.Runtime.InteropServices.Marshal.AllocHGlobal(local7) //(Int32 cb)
		    intPtr = intPtr2
		    intPtr = intPtr2

		    FMOD.RESULT rESULT2 = FMOD.Studio.CommandReplay.FMOD_Studio_CommandReplay_GetCommandString(local7, commandIndex, intPtr, local7) //(IntPtr replay, Int32 commandIndex, IntPtr buffer, Int32 length)
		    System.Int32 local16 = rESULT2.value__
		endwhile
        

		if (local16 != 0)
            goto INSN_1815C48C7
        endif

		System.String string = freeHelper.stringFromNative(intPtr) //(IntPtr nativePtr)
		buffer. = string

		INSN_1815C48C7:

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)

		if (freeHelper == 0)
            goto INSN_1815C492A
        endif

		INSN_1815C492A:

		if (local20 != 0)
            goto INSN_1815C494B
        endif
		return local16

		INSN_1815C494B:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT getCommandAtTime(System.Single time, System.Int32& commandIndex)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT setBankPath(System.String bankPath)
		ulong local3 = 0
		ulong local4 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(bankPath) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_1815C50C1
        endif

		INSN_1815C50C1:

		if (constant18 != 0)
            goto INSN_1815C50DA
        endif
		return local15
		throw new System.NullReferenceException()

		INSN_1815C50DA:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT start()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT stop()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT seekToTime(System.Single time)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT seekToCommand(System.Int32 commandIndex)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT getPaused(System.Boolean& paused)
		System.Boolean local11 =  != 0
		paused.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT setPaused(System.Boolean paused)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT getPlaybackState(FMOD.Studio.PLAYBACK_STATE& state)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT getCurrentCommand(System.Int32& commandIndex, System.Single& currentTime)
		. = 10
		. = 43
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT release()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT setFrameCallback(FMOD.Studio.COMMANDREPLAY_FRAME_CALLBACK callback)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT setLoadBankCallback(FMOD.Studio.COMMANDREPLAY_LOAD_BANK_CALLBACK callback)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT setCreateInstanceCallback(FMOD.Studio.COMMANDREPLAY_CREATE_INSTANCE_CALLBACK callback)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT getUserData(System.IntPtr& userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	FMOD.RESULT setUserData(System.IntPtr userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static System.Boolean FMOD_Studio_CommandReplay_IsValid(System.IntPtr replay)
		System.Boolean local9 = constant5 != 0
		return local9



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_GetSystem(System.IntPtr replay, System.IntPtr& system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_GetLength(System.IntPtr replay, System.Single& length)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_GetCommandCount(System.IntPtr replay, System.Int32& count)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_GetCommandInfo(System.IntPtr replay, System.Int32 commandindex, FMOD.Studio.COMMAND_INFO& info)
		. = 10
		. = 40
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_GetCommandString(System.IntPtr replay, System.Int32 commandIndex, System.IntPtr buffer, System.Int32 length)
		. = 10
		. = 42
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_GetCommandAtTime(System.IntPtr replay, System.Single time, System.Int32& commandIndex)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_SetBankPath(System.IntPtr replay, System.Byte[] bankPath)
		ulong local2 = 0
		. = 10
		. = 37
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_Start(System.IntPtr replay)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_Stop(System.IntPtr replay)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_SeekToTime(System.IntPtr replay, System.Single time)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_SeekToCommand(System.IntPtr replay, System.Int32 commandIndex)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_GetPaused(System.IntPtr replay, System.Boolean& paused)
		System.Boolean local11 =  != 0
		paused.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_SetPaused(System.IntPtr replay, System.Boolean paused)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_GetPlaybackState(System.IntPtr replay, FMOD.Studio.PLAYBACK_STATE& state)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_GetCurrentCommand(System.IntPtr replay, System.Int32& commandIndex, System.Single& currentTime)
		. = 10
		. = 43
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_Release(System.IntPtr replay)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_SetFrameCallback(System.IntPtr replay, FMOD.Studio.COMMANDREPLAY_FRAME_CALLBACK callback)

		replay.GetObjectData()
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_SetLoadBankCallback(System.IntPtr replay, FMOD.Studio.COMMANDREPLAY_LOAD_BANK_CALLBACK callback)

		replay.GetObjectData()
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_SetCreateInstanceCallback(System.IntPtr replay, FMOD.Studio.COMMANDREPLAY_CREATE_INSTANCE_CALLBACK callback)

		replay.GetObjectData()
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_GetUserData(System.IntPtr replay, System.IntPtr& userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	static FMOD.RESULT FMOD_Studio_CommandReplay_SetUserData(System.IntPtr replay, System.IntPtr userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	System.Void .ctor(System.IntPtr ptr)
		this.handle = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	System.Boolean hasHandle()

		[instruction error - managed method being called is null]
		return IntPtr



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	System.Void clearHandle()
		return
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.CommandReplay
	System.Boolean isValid()

		[instruction error - managed method being called is null]

		if (IntPtr == 0)
		    return IntPtr
		endif
        
		System.Boolean local11 = constant11 != 0
		return local11


