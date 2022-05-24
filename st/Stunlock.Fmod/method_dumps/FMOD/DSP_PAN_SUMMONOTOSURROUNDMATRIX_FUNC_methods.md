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
            goto INSN_1815CBADC
        endif
		System.Int64 local14 = 0xFFFF
		System.Delegate local15 = delegates[1]
		System.Delegate local16 = delegates[0]

		if (local15.method_info != local14)
            goto INSN_1815CB7BE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815CB7BE:

		if (local17 == 0)
            goto INSN_1815CB80E
        endif

		if ( != 8)
            goto INSN_1815CB7D8
        endif

		INSN_1815CB7D8:

		INSN_1815CB80E:

		if (local16 == 0)
            goto INSN_1815CBA3A
        endif
		System.Int64 local23 = 0xFFFF

		if (local15.method_info == local23)
            goto INSN_1815CB7D8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local16 != 1)
            goto INSN_1815CB7D8
        endif

		if ( == 0)
            goto INSN_1815CB7D8
        endif

		if (constant13 == 0)
            goto INSN_1815CB925
        endif

		if (constant13 == 0)
            goto INSN_1815CB912
        endif
		ulong local25 = 0

		if (local25 >= local27)
            goto INSN_1815CB899
        endif
		local25 += local25

		if (local25 == local27)
            goto INSN_1815CB8F6
        endif
		local25 += 1

		INSN_1815CB899:
		  = local25.

		INSN_1815CB8F6:
		dsp_state += dsp_state
		 += 312
		 += constant18

		INSN_1815CB912:
		 += 20
		 += constant21
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CB925:

		if (constant22 == 0)
            goto INSN_1815CB9E6
        endif
		ulong local33 = 0

		if (local33 >= local34)
            goto INSN_1815CB979
        endif
		local33 += local33

		if (local33 == local34)
            goto INSN_1815CB9CA
        endif
		local33 += 1

		INSN_1815CB979:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CB9CA:
		targetSpeakerMode += targetSpeakerMode
		 += 312
		 += constant24

		INSN_1815CB9E6:

		INSN_1815CBA3A:
		local10 += 1
		return constant26

		INSN_1815CBADC:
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


