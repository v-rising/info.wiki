Type: DSP_SETPARAM_DATA_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_DATA_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_DATA_CALLBACK
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Int32 index, System.IntPtr data, System.UInt32 length)
		System.Delegate[] delegates = this.delegates
		ulong local6 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local8 = 1
		endif
        

		if (local8 == 0)
            goto INSN_182FE9F30
        endif
		System.Int64 local10 = 0xFFFF
		System.Delegate local11 = delegates[1]
		System.Delegate local12 = delegates[0]

		if (local11.method_info != local10)
            goto INSN_182FE9CBE
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE9CBE:

		if (local13 == 0)
            goto INSN_182FE9CF5
        endif

		if ( != 4)
            goto INSN_182FE9CD8
        endif

		INSN_182FE9CD8:

		INSN_182FE9CF5:

		if (local12 == 0)
            goto INSN_182FE9ED1
        endif
		System.Int64 local15 = 0xFFFF

		if (local11.method_info == local15)
            goto INSN_182FE9CD8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local12 != 1)
            goto INSN_182FE9CD8
        endif

		if ( == 0)
            goto INSN_182FE9CD8
        endif

		if (constant9 == 0)
            goto INSN_182FE9DFA
        endif

		if (constant9 == 0)
            goto INSN_182FE9DE7
        endif
		ulong local17 = 0

		if (local17 >= local19)
            goto INSN_182FE9D87
        endif
		local17 += local17

		if (local17 == local19)
            goto INSN_182FE9DCB
        endif
		local17 += 1

		INSN_182FE9D87:
		  = local17.

		INSN_182FE9DCB:
		dsp_state += dsp_state
		 += 312
		 += constant14

		INSN_182FE9DE7:
		 += 20
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE9DFA:

		if (constant18 == 0)
            goto INSN_182FE9E98
        endif
		ulong local21 = 0

		if (local21 >= local22)
            goto INSN_182FE9E47
        endif
		local21 += local21

		if (local21 == local22)
            goto INSN_182FE9E7C
        endif
		local21 += 1

		INSN_182FE9E47:
		  = local21.

		INSN_182FE9E7C:
		dsp_state += dsp_state
		 += 312
		 += constant20

		INSN_182FE9E98:

		INSN_182FE9ED1:
		local6 += 1
		return constant22

		INSN_182FE9F30:
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_DATA_CALLBACK
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Int32 index, System.IntPtr data, System.UInt32 length, System.AsyncCallback callback, System.Object object)
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_DATA_CALLBACK
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


