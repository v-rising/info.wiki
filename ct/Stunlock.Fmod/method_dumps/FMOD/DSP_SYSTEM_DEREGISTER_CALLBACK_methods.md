Type: DSP_SYSTEM_DEREGISTER_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SYSTEM_DEREGISTER_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SYSTEM_DEREGISTER_CALLBACK
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state)
		System.Delegate[] delegates = this.delegates
		ulong local3 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        

		if (local5 == 0)
            goto INSN_182FE22F3
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_182FE21EE
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE21EE:

		if (local7 == 0)
            goto INSN_182FE2218
        endif

		if ( != 1)
            goto INSN_182FE2208
        endif

		INSN_182FE2208:

		INSN_182FE2218:

		if ( == 0)
            goto INSN_182FE22BC
        endif
		System.Int64 local8 = 0xFFFF

		if ( == local8)
            goto INSN_182FE2208
        endif
		  = local8.

		if (dsp_state != 1)
            goto INSN_182FE2208
        endif

		if ( == 0)
            goto INSN_182FE2208
        endif

		if (local8 == 0)
            goto INSN_182FE2277
        endif

		if (local8 == 0)
            goto INSN_182FE2270
        endif

		INSN_182FE2270:

		INSN_182FE2277:

		if (local8 == 0)
            goto INSN_182FE229A
        endif

		INSN_182FE229A:
		local8 += local8

		INSN_182FE22BC:
		local3 += 1
		return local8

		INSN_182FE22F3:
		return local3



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SYSTEM_DEREGISTER_CALLBACK
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.AsyncCallback callback, System.Object object)
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SYSTEM_DEREGISTER_CALLBACK
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


