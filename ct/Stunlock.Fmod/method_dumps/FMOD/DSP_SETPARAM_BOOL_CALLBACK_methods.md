Type: DSP_SETPARAM_BOOL_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_BOOL_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_BOOL_CALLBACK
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Int32 index, System.Boolean value)
		System.Delegate[] delegates = this.delegates
		ulong local5 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        

		if (local7 == 0)
            goto INSN_182FE9AFE
        endif
		System.Int64 local9 = 0xFFFF
		System.Delegate local10 = delegates[1]
		System.Delegate local11 = delegates[0]

		if (local10.method_info != local9)
            goto INSN_182FE98AE
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE98AE:

		if (local12 == 0)
            goto INSN_182FE98E1
        endif

		if ( != 3)
            goto INSN_182FE98C8
        endif

		INSN_182FE98C8:

		INSN_182FE98E1:

		if (local11 == 0)
            goto INSN_182FE9AB3
        endif
		System.Int64 local13 = 0xFFFF

		if (local10.method_info == local13)
            goto INSN_182FE98C8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local11 != 1)
            goto INSN_182FE98C8
        endif

		if ( == 0)
            goto INSN_182FE98C8
        endif

		if (constant8 == 0)
            goto INSN_182FE99E3
        endif

		if (constant8 == 0)
            goto INSN_182FE99D0
        endif
		ulong local15 = 0

		if (local15 >= local17)
            goto INSN_182FE9977
        endif
		local15 += local15

		if (local15 == local17)
            goto INSN_182FE99B4
        endif
		local15 += 1

		INSN_182FE9977:
		  = local15.

		INSN_182FE99B4:
		dsp_state += dsp_state
		 += 312
		 += constant13

		INSN_182FE99D0:
		 += 20
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE99E3:

		if (constant17 == 0)
            goto INSN_182FE9A81
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_182FE9A37
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_182FE9A65
        endif
		local18 += 1

		INSN_182FE9A37:
		  = local18.

		INSN_182FE9A65:
		dsp_state += dsp_state
		 += 312
		 += constant19

		INSN_182FE9A81:

		INSN_182FE9AB3:
		local5 += 1
		return constant21

		INSN_182FE9AFE:
		return value



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_BOOL_CALLBACK
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Int32 index, System.Boolean value, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_BOOL_CALLBACK
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


