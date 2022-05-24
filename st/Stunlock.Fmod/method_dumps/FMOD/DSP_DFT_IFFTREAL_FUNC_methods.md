Type: DSP_DFT_IFFTREAL_FUNC


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_DFT_IFFTREAL_FUNC
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_DFT_IFFTREAL_FUNC
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Int32 size, System.IntPtr dft, System.IntPtr signal, System.IntPtr window, System.Int32 signalhop)
		System.Delegate[] delegates = this.delegates
		ulong local8 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		endif
        

		if (1 == 0)
            goto INSN_1815C6DCB
        endif

		if ( != 0xFFFF)
            goto INSN_1815C6C13
        endif
		throw new System.ExecutionEngineException()

		INSN_1815C6C13:

		if (local12 == 0)
            goto INSN_1815C6C55
        endif

		if ( != 6)
            goto INSN_1815C6C2D
        endif

		INSN_1815C6C2D:

		INSN_1815C6C55:

		if ( == 0)
            goto INSN_1815C6D55
        endif

		if ( == 0xFFFF)
            goto INSN_1815C6C2D
        endif

		if (dsp_state != 1)
            goto INSN_1815C6C2D
        endif

		if (constant15 == 0)
            goto INSN_1815C6CE0
        endif

		if (constant15 == 0)
            goto INSN_1815C6CD6
        endif

		INSN_1815C6CD6:

		INSN_1815C6CE0:

		if (constant15 == 0)
            goto INSN_1815C6D2A
        endif

		INSN_1815C6D2A:

		INSN_1815C6D55:
		local8 += 1
		return constant15

		INSN_1815C6DCB:
		return local8



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_DFT_IFFTREAL_FUNC
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Int32 size, System.IntPtr dft, System.IntPtr signal, System.IntPtr window, System.Int32 signalhop, System.AsyncCallback callback, System.Object object)
		ulong local9 = 0
		return local9



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_DFT_IFFTREAL_FUNC
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


