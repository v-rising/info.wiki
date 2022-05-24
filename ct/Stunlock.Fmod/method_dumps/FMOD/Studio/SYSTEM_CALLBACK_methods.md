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
            goto INSN_182FFA364
        endif
		System.Int64 local11 = 0xFFFF
		System.Delegate local12 = delegates[1]
		System.Delegate local13 = delegates[0]

		if (local12.method_info != local11)
            goto INSN_182FFA0EE
        endif
		throw new System.ExecutionEngineException()

		INSN_182FFA0EE:

		if (local14 == 0)
            goto INSN_182FFA11C
        endif

		if ( != 4)
            goto INSN_182FFA301
        endif

		INSN_182FFA11C:

		if (local13 == 0)
            goto INSN_182FFA301
        endif
		System.Int64 local15 = 0xFFFF

		if (local12.method_info == local15)
            goto INSN_182FFA301
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (system != 1)
            goto INSN_182FFA301
        endif

		if ( == 0)
            goto INSN_182FFA301
        endif

		if (constant9 == 0)
            goto INSN_182FFA22A
        endif

		if (constant9 == 0)
            goto INSN_182FFA217
        endif
		ulong local17 = 0

		if (local17 >= local19)
            goto INSN_182FFA1B7
        endif
		local17 += local17

		if (local17 == local19)
            goto INSN_182FFA1FB
        endif
		local17 += 1

		INSN_182FFA1B7:
		  = local17.

		INSN_182FFA1FB:
		system += system
		 += 312
		 += constant14

		INSN_182FFA217:
		 += 20
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FFA22A:

		if (constant18 == 0)
            goto INSN_182FFA2C8
        endif
		ulong local21 = 0

		if (local21 >= local22)
            goto INSN_182FFA277
        endif
		local21 += local21

		if (local21 == local22)
            goto INSN_182FFA2AC
        endif
		local21 += 1

		INSN_182FFA277:
		  = local21.

		INSN_182FFA2AC:
		system += system
		 += 312
		 += constant20

		INSN_182FFA2C8:

		INSN_182FFA301:
		local6 += 1
		return constant22

		INSN_182FFA364:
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


