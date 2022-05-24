Type: StringWrapper


	Generated Pseudocode:

	Declaring Type: FMOD.StringWrapper
	System.Void .ctor(System.IntPtr ptr)
		this.nativeUtf8Ptr = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.StringWrapper
	static System.String op_Implicit(FMOD.StringWrapper fstring)
		ulong local2 = 0
		ulong local3 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.String string = freeHelper.stringFromNative()

		if (freeHelper != 0)
		endif
        

		if (constant10 != 0)
            goto INSN_1815E5117
        endif
		return string
		throw new System.NullReferenceException()

		INSN_1815E5117:


