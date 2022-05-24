Type: FmodDebug


	Generated Pseudocode:

	Declaring Type: FMOD.FmodDebug
	static FMOD.RESULT Initialize(FMOD.DEBUG_FLAGS flags, FMOD.DEBUG_MODE mode, FMOD.DEBUG_CALLBACK callback, System.String filename)
		System.Int32 local5 = mode.value__
		System.UInt32 local6 = flags.value__
		ulong local7 = 0
		ulong local8 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(filename) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_182FF555D
        endif

		INSN_182FF555D:

		if (constant17 != 0)
            goto INSN_182FF557F
        endif
		return local19
		throw new System.NullReferenceException()

		INSN_182FF557F:



	Generated Pseudocode:

	Declaring Type: FMOD.FmodDebug
	static FMOD.RESULT FMOD5_Debug_Initialize(FMOD.DEBUG_FLAGS flags, FMOD.DEBUG_MODE mode, FMOD.DEBUG_CALLBACK callback, System.Byte[] filename)
		ulong local4 = 0
		System.Int32 local5 = mode.value__
		System.UInt32 local6 = flags.value__
		. = 10
		. = 22

		System.ComponentModel.IExtenderProvider[] extenderProviders = local6.GetExtenderProviders()
		return extenderProviders


