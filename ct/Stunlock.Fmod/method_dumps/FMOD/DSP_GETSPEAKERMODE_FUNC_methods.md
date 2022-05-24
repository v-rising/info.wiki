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
            goto INSN_182FE533D
        endif
		System.Int64 local9 = 0xFFFF
		System.Delegate local10 = delegates[1]
		System.Delegate local11 = delegates[0]

		if (local10.method_info != local9)
            goto INSN_182FE50FE
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE50FE:

		if (local12 == 0)
            goto INSN_182FE5130
        endif

		if ( != 3)
            goto INSN_182FE5118
        endif

		INSN_182FE5118:

		INSN_182FE5130:

		if (local11 == 0)
            goto INSN_182FE52F3
        endif
		System.Int64 local13 = 0xFFFF

		if (local10.method_info == local13)
            goto INSN_182FE5118
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local11 != 1)
            goto INSN_182FE5118
        endif

		if ( == 0)
            goto INSN_182FE5118
        endif

		if (constant8 == 0)
            goto INSN_182FE5232
        endif

		if (constant8 == 0)
            goto INSN_182FE521F
        endif
		ulong local15 = 0

		if (local15 >= local17)
            goto INSN_182FE51C7
        endif
		local15 += local15

		if (local15 == local17)
            goto INSN_182FE5203
        endif
		local15 += 1

		INSN_182FE51C7:
		  = local15.

		INSN_182FE5203:
		dsp_state += dsp_state
		 += 312
		 += constant13

		INSN_182FE521F:
		 += 20
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE5232:

		if (constant17 == 0)
            goto INSN_182FE52C2
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_182FE5279
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_182FE52A6
        endif
		local18 += 1

		INSN_182FE5279:
		  = local18.

		INSN_182FE52A6:
		dsp_state += dsp_state
		 += 312
		 += constant19

		INSN_182FE52C2:

		INSN_182FE52F3:
		local5 += 1
		return constant21

		INSN_182FE533D:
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


