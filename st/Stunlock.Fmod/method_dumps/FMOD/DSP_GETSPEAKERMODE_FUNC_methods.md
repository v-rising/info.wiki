Type: DSP_GETSPEAKERMODE_FUNC


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETSPEAKERMODE_FUNC
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETSPEAKERMODE_FUNC
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Int32& speakermode_mixer, System.Int32& speakermode_output)
		System.Delegate[] delegates = this.delegates
		ulong local5 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        

		if (local7 == 0)
            goto INSN_1815C9A4D
        endif
		System.Int64 local9 = 0xFFFF
		System.Delegate local10 = delegates[1]
		System.Delegate local11 = delegates[0]

		if (local10.method_info != local9)
            goto INSN_1815C980E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815C980E:

		if (local12 == 0)
            goto INSN_1815C9840
        endif

		if ( != 3)
            goto INSN_1815C9828
        endif

		INSN_1815C9828:

		INSN_1815C9840:

		if (local11 == 0)
            goto INSN_1815C9A03
        endif
		System.Int64 local13 = 0xFFFF

		if (local10.method_info == local13)
            goto INSN_1815C9828
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local11 != 1)
            goto INSN_1815C9828
        endif

		if ( == 0)
            goto INSN_1815C9828
        endif

		if (constant8 == 0)
            goto INSN_1815C9942
        endif

		if (constant8 == 0)
            goto INSN_1815C992F
        endif
		ulong local15 = 0

		if (local15 >= local17)
            goto INSN_1815C98D7
        endif
		local15 += local15

		if (local15 == local17)
            goto INSN_1815C9913
        endif
		local15 += 1

		INSN_1815C98D7:
		  = local15.

		INSN_1815C9913:
		dsp_state += dsp_state
		 += 312
		 += constant13

		INSN_1815C992F:
		 += 20
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815C9942:

		if (constant17 == 0)
            goto INSN_1815C99D2
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_1815C9989
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_1815C99B6
        endif
		local18 += 1

		INSN_1815C9989:
		  = local18.

		INSN_1815C99B6:
		dsp_state += dsp_state
		 += 312
		 += constant19

		INSN_1815C99D2:

		INSN_1815C9A03:
		local5 += 1
		return constant21

		INSN_1815C9A4D:
		return speakermode_output



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETSPEAKERMODE_FUNC
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Int32& speakermode_mixer, System.Int32& speakermode_output, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETSPEAKERMODE_FUNC
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.Int32& speakermode_mixer, System.Int32& speakermode_output, System.IAsyncResult result)
		return 
		throw new System.NullReferenceException()


