Type: DSP_PAN_SUMMONOMATRIX_FUNC


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMMONOMATRIX_FUNC
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMMONOMATRIX_FUNC
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Int32 sourceSpeakerMode, System.Single lowFrequencyGain, System.Single overallGain, System.IntPtr matrix)
		System.Delegate[] delegates = this.delegates
		ulong local7 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local9 = 1
		endif
        

		if (local9 == 0)
            goto INSN_1815CB555
        endif
		System.Int64 local11 = 0xFFFF
		System.Delegate local12 = delegates[1]
		System.Delegate local13 = delegates[0]

		if (local12.method_info != local11)
            goto INSN_1815CB2CE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815CB2CE:

		if (local14 == 0)
            goto INSN_1815CB30B
        endif

		if ( != 5)
            goto INSN_1815CB2E8
        endif

		INSN_1815CB2E8:

		INSN_1815CB30B:

		if (local13 == 0)
            goto INSN_1815CB4F1
        endif
		System.Int64 local17 = 0xFFFF

		if (local12.method_info == local17)
            goto INSN_1815CB2E8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local13 != 1)
            goto INSN_1815CB2E8
        endif

		if ( == 0)
            goto INSN_1815CB2E8
        endif

		if (constant10 == 0)
            goto INSN_1815CB410
        endif

		if (constant10 == 0)
            goto INSN_1815CB3FD
        endif
		ulong local19 = 0

		if (local19 >= local21)
            goto INSN_1815CB397
        endif
		local19 += local19

		if (local19 == local21)
            goto INSN_1815CB3E1
        endif
		local19 += 1

		INSN_1815CB397:
		  = local19.

		INSN_1815CB3E1:
		dsp_state += dsp_state
		 += 312
		 += constant15

		INSN_1815CB3FD:
		 += 20
		 += constant18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CB410:

		if (constant19 == 0)
            goto INSN_1815CB4B0
        endif
		ulong local24 = 0

		if (local24 >= local25)
            goto INSN_1815CB459
        endif
		local24 += local24

		if (local24 == local25)
            goto INSN_1815CB494
        endif
		local24 += 1

		INSN_1815CB459:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CB494:
		sourceSpeakerMode += sourceSpeakerMode
		 += 312
		 += constant21

		INSN_1815CB4B0:

		INSN_1815CB4F1:
		local7 += 1
		return constant23

		INSN_1815CB555:
		return sourceSpeakerMode



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMMONOMATRIX_FUNC
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Int32 sourceSpeakerMode, System.Single lowFrequencyGain, System.Single overallGain, System.IntPtr matrix, System.AsyncCallback callback, System.Object object)
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMMONOMATRIX_FUNC
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


