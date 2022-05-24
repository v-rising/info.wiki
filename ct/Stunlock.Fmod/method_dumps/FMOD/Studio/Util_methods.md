Type: Util


	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Util
	static FMOD.RESULT parseID(System.String idString, System.Guid& id)
		ulong local3 = 0
		ulong local4 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.Byte[] byteArray = freeHelper.byteFromStringUTF8(idString) //(String s)

		if (byteArray != 0)
		endif
        

		if (freeHelper == 0)
            goto INSN_185E8F3F0
        endif

		INSN_185E8F3F0:

		if (constant17 != 0)
            goto INSN_185E8F40E
        endif
		return local15
		throw new System.NullReferenceException()

		INSN_185E8F40E:



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.Util
	static FMOD.RESULT FMOD_Studio_ParseID(System.Byte[] idString, System.Guid& id)
		ulong local2 = 0
		. = 10
		. = 19
		return constant4


