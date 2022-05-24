Type: DSP_PAN_SUMSURROUNDMATRIX_FUNC


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMSURROUNDMATRIX_FUNC
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMSURROUNDMATRIX_FUNC
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Int32 sourceSpeakerMode, System.Int32 targetSpeakerMode, System.Single direction, System.Single extent, System.Single rotation, System.Single lowFrequencyGain, System.Single overallGain, System.Int32 matrixHop, System.IntPtr matrix, FMOD.DSP_PAN_SURROUND_FLAGS flags)
		System.Delegate[] delegates = this.delegates
		ulong local13 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local15 = 1
		endif
        

		if (local15 == 0)
            goto INSN_1815CCCAE
        endif
		System.Int64 local17 = 0xFFFF
		System.Delegate local18 = delegates[1]
		System.Delegate local19 = delegates[0]

		if (local18.method_info != local17)
            goto INSN_1815CC8CE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815CC8CE:

		if (local20 == 0)
            goto INSN_1815CC8F4
        endif

		if ( != 11)
            goto INSN_1815CCB98
        endif

		INSN_1815CC8F4:

		if (local19 == 0)
            goto INSN_1815CCBE3
        endif
		System.Int64 local21 = 0xFFFF

		if (local18.method_info == local21)
            goto INSN_1815CCB90
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (dsp_state != 1)
            goto INSN_1815CCB90
        endif

		if ( == 0)
            goto INSN_1815CCB90
        endif

		if (constant15 == 0)
            goto INSN_1815CCA41
        endif

		if (constant15 == 0)
            goto INSN_1815CCA2B
        endif
		ulong local23 = 0

		if (local23 >= local25)
            goto INSN_1815CC98F
        endif
		local23 += local23

		if (local23 == local25)
            goto INSN_1815CCA0C
        endif
		local23 += 1

		INSN_1815CC98F:
		  = local23.

		INSN_1815CCA0C:
		dsp_state += dsp_state
		 += 312
		 += constant20

		INSN_1815CCA2B:
		 += 20
		 += constant25
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CCA41:

		if (constant26 == 0)
            goto INSN_1815CCB1A
        endif
		ulong local34 = 0

		if (local34 >= local35)
            goto INSN_1815CCA8D
        endif
		local34 += local34

		if (local34 == local35)
            goto INSN_1815CCAFE
        endif
		local34 += 1

		INSN_1815CCA8D:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CCAFE:
		sourceSpeakerMode += sourceSpeakerMode
		 += 312
		 += constant28

		INSN_1815CCB1A:
		 += constant32

		[instruction error - managed method being called is null]

		INSN_1815CCB90:

		INSN_1815CCB98:

		INSN_1815CCBE3:
		sourceSpeakerMode = targetSpeakerMode
		local13 += 1
		return constant40

		INSN_1815CCCAE:
		return targetSpeakerMode



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMSURROUNDMATRIX_FUNC
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Int32 sourceSpeakerMode, System.Int32 targetSpeakerMode, System.Single direction, System.Single extent, System.Single rotation, System.Single lowFrequencyGain, System.Single overallGain, System.Int32 matrixHop, System.IntPtr matrix, FMOD.DSP_PAN_SURROUND_FLAGS flags, System.AsyncCallback callback, System.Object object)
		System.Int32 96 = 96
		return Single



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMSURROUNDMATRIX_FUNC
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


