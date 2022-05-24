Type: DSP_PAN_SUMSTEREOTOSURROUNDMATRIX_FUNC


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMSTEREOTOSURROUNDMATRIX_FUNC
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMSTEREOTOSURROUNDMATRIX_FUNC
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Int32 targetSpeakerMode, System.Single direction, System.Single extent, System.Single rotation, System.Single lowFrequencyGain, System.Single overallGain, System.Int32 matrixHop, System.IntPtr matrix)
		System.Delegate[] delegates = this.delegates
		ulong local11 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local13 = 1
		endif
        

		if (local13 == 0)
            goto INSN_182FE7EF9
        endif
		System.Int64 local15 = 0xFFFF
		System.Delegate local16 = delegates[1]
		System.Delegate local17 = delegates[0]

		if (local16.method_info != local15)
            goto INSN_182FE7BBE
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE7BBE:

		if (local18 == 0)
            goto INSN_182FE7C15
        endif

		if ( != 9)
            goto INSN_182FE7BD8
        endif

		INSN_182FE7BD8:

		INSN_182FE7C15:

		if (local17 == 0)
            goto INSN_182FE7E58
        endif
		System.Int64 local25 = 0xFFFF

		if (local16.method_info == local25)
            goto INSN_182FE7BD8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local17 != 1)
            goto INSN_182FE7BD8
        endif

		if ( == 0)
            goto INSN_182FE7BD8
        endif

		if (constant14 == 0)
            goto INSN_182FE7D3A
        endif

		if (constant14 == 0)
            goto INSN_182FE7D27
        endif
		ulong local27 = 0

		if (local27 >= local29)
            goto INSN_182FE7CA7
        endif
		local27 += local27

		if (local27 == local29)
            goto INSN_182FE7D0B
        endif
		local27 += 1

		INSN_182FE7CA7:
		  = local27.

		INSN_182FE7D0B:
		dsp_state += dsp_state
		 += 312
		 += constant19

		INSN_182FE7D27:
		 += 20
		 += constant22
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE7D3A:

		if (constant23 == 0)
            goto INSN_182FE7DFD
        endif
		ulong local36 = 0

		if (local36 >= local37)
            goto INSN_182FE7D89
        endif
		local36 += local36

		if (local36 == local37)
            goto INSN_182FE7DE1
        endif
		local36 += 1

		INSN_182FE7D89:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE7DE1:
		targetSpeakerMode += targetSpeakerMode
		 += 312
		 += constant25

		INSN_182FE7DFD:

		INSN_182FE7E58:
		local11 += 1

		INSN_182FE7EF9:
		return constant28



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMSTEREOTOSURROUNDMATRIX_FUNC
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Int32 targetSpeakerMode, System.Single direction, System.Single extent, System.Single rotation, System.Single lowFrequencyGain, System.Single overallGain, System.Int32 matrixHop, System.IntPtr matrix, System.AsyncCallback callback, System.Object object)
		System.Int32 80 = 80
		return Single



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMSTEREOTOSURROUNDMATRIX_FUNC
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


