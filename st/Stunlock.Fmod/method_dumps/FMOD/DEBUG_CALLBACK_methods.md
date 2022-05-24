Type: DEBUG_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.DEBUG_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DEBUG_CALLBACK
	FMOD.RESULT Invoke(FMOD.DEBUG_FLAGS flags, System.IntPtr file, System.Int32 line, System.IntPtr func, System.IntPtr message)
		System.Delegate[] delegates = this.delegates
		ulong local7 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local9 = 1
		endif
        

		if (local9 == 0)
            goto INSN_1815C59A4
        endif
		System.Int64 local11 = 0xFFFF
		System.Delegate local12 = delegates[1]
		System.Delegate local13 = delegates[0]

		if (local12.method_info != local11)
            goto INSN_1815C56AE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815C56AE:

		if (local14 == 0)
            goto INSN_1815C5707
        endif

		if ( != 5)
            goto INSN_1815C56E1
        endif

		INSN_1815C56E1:

		INSN_1815C5707:

		if (local13 == 0)
            goto INSN_1815C5937
        endif
		System.Int64 local18 = 0xFFFF

		if (local12.method_info == local18)
            goto INSN_1815C56E1
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local13 != 1)
            goto INSN_1815C56E1
        endif

		if ( == 0)
            goto INSN_1815C56E1
        endif

		if (constant12 == 0)
            goto INSN_1815C5852
        endif

		if (constant12 == 0)
            goto INSN_1815C580C
        endif
		ulong local19 = 0
		System.Reflection.MethodInfo method_info = local12.method_info

		if (local19 >= local22)
            goto INSN_1815C57A7
        endif
		local19 += local19

		if (local19 == local22)
            goto INSN_1815C57F0
        endif
		local19 += 1

		INSN_1815C57A7:
		  = local19.

		INSN_1815C57F0:
		 += constant18
		method_info += constant17

		INSN_1815C580C:
		System.Reflection.MethodInfo method_info2 = local12.method_info
		method_info2 += method_info2
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815C5852:
		System.Reflection.MethodInfo method_info3 = local12.method_info

		if (constant22 == 0)
            goto INSN_1815C58FD
        endif
		ulong local30 = 0

		if (local30 >= local31)
            goto INSN_1815C58A7
        endif
		local30 += local30

		if (local30 == local31)
            goto INSN_1815C58E1
        endif
		local30 += 1

		INSN_1815C58A7:
		  = local30.

		INSN_1815C58E1:
		 += constant25
		method_info3 += constant26

		INSN_1815C58FD:
		  = method_info3.

		INSN_1815C5937:
		local7 += 1
		return method_info3

		INSN_1815C59A4:
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DEBUG_CALLBACK
	System.IAsyncResult BeginInvoke(FMOD.DEBUG_FLAGS flags, System.IntPtr file, System.Int32 line, System.IntPtr func, System.IntPtr message, System.AsyncCallback callback, System.Object object)
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: FMOD.DEBUG_CALLBACK
	FMOD.RESULT EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


