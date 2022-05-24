Type: DSP_SETPARAM_INT_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_INT_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_INT_CALLBACK
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Int32 index, System.Int32 value)
		System.Delegate[] delegates = this.delegates
		ulong local5 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        

		if (local7 == 0)
            goto INSN_1815CEDBD
        endif
		System.Int64 local9 = 0xFFFF
		System.Delegate local10 = delegates[1]
		System.Delegate local11 = delegates[0]

		if (local10.method_info != local9)
            goto INSN_1815CEB7E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815CEB7E:

		if (local12 == 0)
            goto INSN_1815CEBB0
        endif

		if ( != 3)
            goto INSN_1815CEB98
        endif

		INSN_1815CEB98:

		INSN_1815CEBB0:

		if (local11 == 0)
            goto INSN_1815CED73
        endif
		System.Int64 local13 = 0xFFFF

		if (local10.method_info == local13)
            goto INSN_1815CEB98
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local11 != 1)
            goto INSN_1815CEB98
        endif

		if ( == 0)
            goto INSN_1815CEB98
        endif

		if (constant8 == 0)
            goto INSN_1815CECB2
        endif

		if (constant8 == 0)
            goto INSN_1815CEC9F
        endif
		ulong local15 = 0

		if (local15 >= local17)
            goto INSN_1815CEC47
        endif
		local15 += local15

		if (local15 == local17)
            goto INSN_1815CEC83
        endif
		local15 += 1

		INSN_1815CEC47:
		  = local15.

		INSN_1815CEC83:
		dsp_state += dsp_state
		 += 312
		 += constant13

		INSN_1815CEC9F:
		 += 20
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CECB2:

		if (constant17 == 0)
            goto INSN_1815CED42
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_1815CECF9
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_1815CED26
        endif
		local18 += 1

		INSN_1815CECF9:
		  = local18.

		INSN_1815CED26:
		dsp_state += dsp_state
		 += 312
		 += constant19

		INSN_1815CED42:

		INSN_1815CED73:
		index = value
		local5 += 1
		return constant21

		INSN_1815CEDBD:
		return index



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_INT_CALLBACK
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Int32 index, System.Int32 value, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_INT_CALLBACK
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


