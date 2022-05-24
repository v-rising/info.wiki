Type: SYSTEM_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.Studio.SYSTEM_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.SYSTEM_CALLBACK
	FMOD.RESULT Invoke(System.IntPtr system, FMOD.Studio.SYSTEM_CALLBACK_TYPE type, System.IntPtr commanddata, System.IntPtr userdata)
		System.Delegate[] delegates = this.delegates
		ulong local6 = 0
		System.UInt32 local7 = type.value__

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local9 = 1
		endif
        

		if (local9 == 0)
            goto INSN_1815DEE44
        endif
		System.Int64 local11 = 0xFFFF
		System.Delegate local12 = delegates[1]
		System.Delegate local13 = delegates[0]

		if (local12.method_info != local11)
            goto INSN_1815DEBCE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815DEBCE:

		if (local14 == 0)
            goto INSN_1815DEBFC
        endif

		if ( != 4)
            goto INSN_1815DEDE1
        endif

		INSN_1815DEBFC:

		if (local13 == 0)
            goto INSN_1815DEDE1
        endif
		System.Int64 local15 = 0xFFFF

		if (local12.method_info == local15)
            goto INSN_1815DEDE1
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (system != 1)
            goto INSN_1815DEDE1
        endif

		if ( == 0)
            goto INSN_1815DEDE1
        endif

		if (constant9 == 0)
            goto INSN_1815DED0A
        endif

		if (constant9 == 0)
            goto INSN_1815DECF7
        endif
		ulong local17 = 0

		if (local17 >= local19)
            goto INSN_1815DEC97
        endif
		local17 += local17

		if (local17 == local19)
            goto INSN_1815DECDB
        endif
		local17 += 1

		INSN_1815DEC97:
		  = local17.

		INSN_1815DECDB:
		system += system
		 += 312
		 += constant14

		INSN_1815DECF7:
		 += 20
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815DED0A:

		if (constant18 == 0)
            goto INSN_1815DEDA8
        endif
		ulong local21 = 0

		if (local21 >= local22)
            goto INSN_1815DED57
        endif
		local21 += local21

		if (local21 == local22)
            goto INSN_1815DED8C
        endif
		local21 += 1

		INSN_1815DED57:
		  = local21.

		INSN_1815DED8C:
		system += system
		 += 312
		 += constant20

		INSN_1815DEDA8:

		INSN_1815DEDE1:
		local6 += 1
		return constant22

		INSN_1815DEE44:
		return commanddata



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.SYSTEM_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr system, FMOD.Studio.SYSTEM_CALLBACK_TYPE type, System.IntPtr commanddata, System.IntPtr userdata, System.AsyncCallback callback, System.Object object)
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.SYSTEM_CALLBACK
	FMOD.RESULT EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


