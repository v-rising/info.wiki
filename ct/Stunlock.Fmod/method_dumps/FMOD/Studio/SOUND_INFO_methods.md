Type: SOUND_INFO


	Generated Pseudocode:

	Declaring Type: FMOD.Studio.SOUND_INFO
	System.String get_name()
		ulong local2 = 0
		ulong local3 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		if (this.mode == 0x10000800)

		    System.String string = freeHelper.stringFromNative()
		else
		    System.String empty = System.String.Empty
		endif
        

		if (freeHelper == 0)
            goto INSN_182FF95B9
        endif

		INSN_182FF95B9:

		if (constant15 != 0)
            goto INSN_182FF95CF
        endif
		return empty
		throw new System.NullReferenceException()

		INSN_182FF95CF:


