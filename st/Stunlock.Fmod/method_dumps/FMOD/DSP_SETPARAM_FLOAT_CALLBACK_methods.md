Type: DSP_SETPARAM_FLOAT_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_FLOAT_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_FLOAT_CALLBACK
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Int32 index, System.Single value)
		System.Delegate[] delegates = this.delegates
		ulong local5 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        

		if (local7 == 0)
            goto INSN_1815CEA1B
        endif
		System.Int64 local9 = 0xFFFF
		System.Delegate local10 = delegates[1]
		System.Delegate local11 = delegates[0]

		if (local10.method_info != local9)
            goto INSN_1815CE7BE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815CE7BE:

		if (local12 == 0)
            goto INSN_1815CE7F0
        endif

		if ( != 3)
            goto INSN_1815CE7D8
        endif

		INSN_1815CE7D8:

		INSN_1815CE7F0:

		if (local11 == 0)
            goto INSN_1815CE9CB
        endif
		System.Int64 local13 = 0xFFFF

		if (local10.method_info == local13)
            goto INSN_1815CE7D8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local11 != 1)
            goto INSN_1815CE7D8
        endif

		if ( == 0)
            goto INSN_1815CE7D8
        endif

		if (constant8 == 0)
            goto INSN_1815CE8F5
        endif

		if (constant8 == 0)
            goto INSN_1815CE8E2
        endif
		ulong local15 = 0

		if (local15 >= local17)
            goto INSN_1815CE887
        endif
		local15 += local15

		if (local15 == local17)
            goto INSN_1815CE8C6
        endif
		local15 += 1

		INSN_1815CE887:
		  = local15.

		INSN_1815CE8C6:
		dsp_state += dsp_state
		 += 312
		 += constant13

		INSN_1815CE8E2:
		 += 20
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CE8F5:

		if (constant17 == 0)
            goto INSN_1815CE995
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_1815CE949
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_1815CE979
        endif
		local18 += 1

		INSN_1815CE949:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CE979:
		index += index
		 += 312
		 += constant19

		INSN_1815CE995:

		INSN_1815CE9CB:
		local5 += 1
		System.Int64 local21 = 0xFFFF
		return constant21

		INSN_1815CEA1B:
		return local21



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_FLOAT_CALLBACK
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Int32 index, System.Single value, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_FLOAT_CALLBACK
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


