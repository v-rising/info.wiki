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
            goto INSN_1815C6A03
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_1815C68FE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815C68FE:

		if (local7 == 0)
            goto INSN_1815C6928
        endif

		if ( != 1)
            goto INSN_1815C6918
        endif

		INSN_1815C6918:

		INSN_1815C6928:

		if ( == 0)
            goto INSN_1815C69CC
        endif
		System.Int64 local8 = 0xFFFF

		if ( == local8)
            goto INSN_1815C6918
        endif
		  = local8.

		if (dsp_state != 1)
            goto INSN_1815C6918
        endif

		if ( == 0)
            goto INSN_1815C6918
        endif

		if (local8 == 0)
            goto INSN_1815C6987
        endif

		if (local8 == 0)
            goto INSN_1815C6980
        endif

		INSN_1815C6980:

		INSN_1815C6987:

		if (local8 == 0)
            goto INSN_1815C69AA
        endif

		INSN_1815C69AA:
		local8 += local8

		INSN_1815C69CC:
		local3 += 1
		return local8

		INSN_1815C6A03:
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


