Type: DSP_PAN_SUMMONOTOSURROUNDMATRIX_FUNC


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMMONOTOSURROUNDMATRIX_FUNC
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMMONOTOSURROUNDMATRIX_FUNC
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Int32 targetSpeakerMode, System.Single direction, System.Single extent, System.Single lowFrequencyGain, System.Single overallGain, System.Int32 matrixHop, System.IntPtr matrix)
		System.Delegate[] delegates = this.delegates
		ulong local10 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local12 = 1
		endif
        

		if (local12 == 0)
            goto INSN_182FE73CC
        endif
		System.Int64 local14 = 0xFFFF
		System.Delegate local15 = delegates[1]
		System.Delegate local16 = delegates[0]

		if (local15.method_info != local14)
            goto INSN_182FE70AE
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE70AE:

		if (local17 == 0)
            goto INSN_182FE70FE
        endif

		if ( != 8)
            goto INSN_182FE70C8
        endif

		INSN_182FE70C8:

		INSN_182FE70FE:

		if (local16 == 0)
            goto INSN_182FE732A
        endif
		System.Int64 local23 = 0xFFFF

		if (local15.method_info == local23)
            goto INSN_182FE70C8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local16 != 1)
            goto INSN_182FE70C8
        endif

		if ( == 0)
            goto INSN_182FE70C8
        endif

		if (constant13 == 0)
            goto INSN_182FE7215
        endif

		if (constant13 == 0)
            goto INSN_182FE7202
        endif
		ulong local25 = 0

		if (local25 >= local27)
            goto INSN_182FE7189
        endif
		local25 += local25

		if (local25 == local27)
            goto INSN_182FE71E6
        endif
		local25 += 1

		INSN_182FE7189:
		  = local25.

		INSN_182FE71E6:
		dsp_state += dsp_state
		 += 312
		 += constant18

		INSN_182FE7202:
		 += 20
		 += constant21
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE7215:

		if (constant22 == 0)
            goto INSN_182FE72D6
        endif
		ulong local33 = 0

		if (local33 >= local34)
            goto INSN_182FE7269
        endif
		local33 += local33

		if (local33 == local34)
            goto INSN_182FE72BA
        endif
		local33 += 1

		INSN_182FE7269:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE72BA:
		targetSpeakerMode += targetSpeakerMode
		 += 312
		 += constant24

		INSN_182FE72D6:

		INSN_182FE732A:
		local10 += 1
		return constant26

		INSN_182FE73CC:
		return constant27



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMMONOTOSURROUNDMATRIX_FUNC
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Int32 targetSpeakerMode, System.Single direction, System.Single extent, System.Single lowFrequencyGain, System.Single overallGain, System.Int32 matrixHop, System.IntPtr matrix, System.AsyncCallback callback, System.Object object)
		ulong local11 = 0
		return local11



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMMONOTOSURROUNDMATRIX_FUNC
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


