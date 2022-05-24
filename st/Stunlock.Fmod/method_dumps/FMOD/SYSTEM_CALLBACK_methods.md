Type: SYSTEM_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.SYSTEM_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.SYSTEM_CALLBACK
	FMOD.RESULT Invoke(System.IntPtr system, FMOD.SYSTEM_CALLBACK_TYPE type, System.IntPtr commanddata1, System.IntPtr commanddata2, System.IntPtr userdata)
		System.Delegate[] delegates = this.delegates
		ulong local7 = 0
		System.UInt32 local8 = type.value__

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local10 = 1
		endif
        

		if (local10 == 0)
            goto INSN_1815B7583
        endif
		System.Int64 local12 = 0xFFFF
		System.Delegate local13 = delegates[1]
		System.Delegate local14 = delegates[0]

		if (local13.method_info != local12)
            goto INSN_1815B72EE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815B72EE:

		if (local15 == 0)
            goto INSN_1815B7321
        endif

		if ( != 5)
            goto INSN_1815B751B
        endif

		INSN_1815B7321:

		if (local14 == 0)
            goto INSN_1815B751B
        endif
		System.Int64 local17 = 0xFFFF

		if (local13.method_info == local17)
            goto INSN_1815B751B
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (system != 1)
            goto INSN_1815B751B
        endif

		if (constant12 == 0)
            goto INSN_1815B743F
        endif

		if (constant12 == 0)
            goto INSN_1815B742C
        endif
		ulong local19 = 0

		if (local19 >= local21)
            goto INSN_1815B73C7
        endif
		local19 += local19

		if (local19 == local21)
            goto INSN_1815B7410
        endif
		local19 += 1

		INSN_1815B73C7:
		  = local19.

		INSN_1815B7410:
		 += constant19
		 += 312
		 += constant17

		INSN_1815B742C:
		 += 20
		 += constant19
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815B743F:

		if (constant21 == 0)
            goto INSN_1815B74DD
        endif
		ulong local24 = 0

		if (local24 >= local25)
            goto INSN_1815B7487
        endif
		local24 += local24

		if (local24 == local25)
            goto INSN_1815B74C1
        endif
		local24 += 1

		INSN_1815B7487:
		  = local24.

		INSN_1815B74C1:
		 += constant25
		 += 312
		 += constant23

		INSN_1815B74DD:

		INSN_1815B751B:
		local7 += 1
		return constant25

		INSN_1815B7583:
		return commanddata1



	Generated Pseudocode:

	Declaring Type: FMOD.SYSTEM_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr system, FMOD.SYSTEM_CALLBACK_TYPE type, System.IntPtr commanddata1, System.IntPtr commanddata2, System.IntPtr userdata, System.AsyncCallback callback, System.Object object)
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: FMOD.SYSTEM_CALLBACK
	FMOD.RESULT EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


