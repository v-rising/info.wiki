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
            goto INSN_182FE6E45
        endif
		System.Int64 local11 = 0xFFFF
		System.Delegate local12 = delegates[1]
		System.Delegate local13 = delegates[0]

		if (local12.method_info != local11)
            goto INSN_182FE6BBE
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE6BBE:

		if (local14 == 0)
            goto INSN_182FE6BFB
        endif

		if ( != 5)
            goto INSN_182FE6BD8
        endif

		INSN_182FE6BD8:

		INSN_182FE6BFB:

		if (local13 == 0)
            goto INSN_182FE6DE1
        endif
		System.Int64 local17 = 0xFFFF

		if (local12.method_info == local17)
            goto INSN_182FE6BD8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local13 != 1)
            goto INSN_182FE6BD8
        endif

		if ( == 0)
            goto INSN_182FE6BD8
        endif

		if (constant10 == 0)
            goto INSN_182FE6D00
        endif

		if (constant10 == 0)
            goto INSN_182FE6CED
        endif
		ulong local19 = 0

		if (local19 >= local21)
            goto INSN_182FE6C87
        endif
		local19 += local19

		if (local19 == local21)
            goto INSN_182FE6CD1
        endif
		local19 += 1

		INSN_182FE6C87:
		  = local19.

		INSN_182FE6CD1:
		dsp_state += dsp_state
		 += 312
		 += constant15

		INSN_182FE6CED:
		 += 20
		 += constant18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE6D00:

		if (constant19 == 0)
            goto INSN_182FE6DA0
        endif
		ulong local24 = 0

		if (local24 >= local25)
            goto INSN_182FE6D49
        endif
		local24 += local24

		if (local24 == local25)
            goto INSN_182FE6D84
        endif
		local24 += 1

		INSN_182FE6D49:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE6D84:
		sourceSpeakerMode += sourceSpeakerMode
		 += 312
		 += constant21

		INSN_182FE6DA0:

		INSN_182FE6DE1:
		local7 += 1
		return constant23

		INSN_182FE6E45:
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


