Type: EVENT_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EVENT_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EVENT_CALLBACK
	FMOD.RESULT Invoke(FMOD.Studio.EVENT_CALLBACK_TYPE type, System.IntPtr _event, System.IntPtr parameters)
		System.Delegate[] delegates = this.delegates
		ulong local5 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        

		if (local7 == 0)
            goto INSN_1815D1CB0
        endif
		System.Int64 local9 = 0xFFFF
		System.Delegate local10 = delegates[1]
		System.Delegate local11 = delegates[0]

		if (local10.method_info != local9)
            goto INSN_1815D1A1E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815D1A1E:

		if (local12 == 0)
            goto INSN_1815D1A63
        endif

		if ( != 3)
            goto INSN_1815D1A47
        endif
		_event = parameters

		INSN_1815D1A47:

		INSN_1815D1A63:

		if (local11 == 0)
            goto INSN_1815D1C63
        endif
		System.Int64 local13 = 0xFFFF

		if (local10.method_info == local13)
            goto INSN_1815D1A47
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local11 != 1)
            goto INSN_1815D1A47
        endif

		if ( == 0)
            goto INSN_1815D1A47
        endif

		if (constant10 == 0)
            goto INSN_1815D1B8E
        endif

		if (constant10 == 0)
            goto INSN_1815D1B52
        endif
		ulong local14 = 0
		System.Reflection.MethodInfo method_info = local10.method_info

		if (local14 >= local17)
            goto INSN_1815D1AF7
        endif
		local14 += local14

		if (local14 == local17)
            goto INSN_1815D1B36
        endif
		local14 += 1

		INSN_1815D1AF7:
		  = local14.

		INSN_1815D1B36:
		 += constant16
		method_info += constant15

		INSN_1815D1B52:
		System.Reflection.MethodInfo method_info2 = local10.method_info
		method_info2 += method_info2
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815D1B8E:
		System.Reflection.MethodInfo method_info3 = local10.method_info

		if (constant20 == 0)
            goto INSN_1815D1C33
        endif
		ulong local21 = 0

		if (local21 >= local22)
            goto INSN_1815D1BE7
        endif
		local21 += local21

		if (local21 == local22)
            goto INSN_1815D1C17
        endif
		local21 += 1

		INSN_1815D1BE7:
		  = local21.

		INSN_1815D1C17:
		 += constant23
		method_info3 += constant24

		INSN_1815D1C33:
		  = method_info3.

		INSN_1815D1C63:
		_event = parameters
		local5 += 1
		System.Int64 local23 = 0xFFFF
		return method_info3

		INSN_1815D1CB0:
		return local23



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EVENT_CALLBACK
	System.IAsyncResult BeginInvoke(FMOD.Studio.EVENT_CALLBACK_TYPE type, System.IntPtr _event, System.IntPtr parameters, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.EVENT_CALLBACK
	FMOD.RESULT EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


