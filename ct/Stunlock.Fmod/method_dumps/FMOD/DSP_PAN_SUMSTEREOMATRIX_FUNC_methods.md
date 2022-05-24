Type: DSP_PAN_SUMSTEREOMATRIX_FUNC


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMSTEREOMATRIX_FUNC
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMSTEREOMATRIX_FUNC
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Int32 sourceSpeakerMode, System.Single pan, System.Single lowFrequencyGain, System.Single overallGain, System.Int32 matrixHop, System.IntPtr matrix)
		System.Delegate[] delegates = this.delegates
		ulong local9 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local11 = 1
		endif
        

		if (local11 == 0)
            goto INSN_182FE790E
        endif
		System.Int64 local13 = 0xFFFF
		System.Delegate local14 = delegates[1]
		System.Delegate local15 = delegates[0]

		if (local14.method_info != local13)
            goto INSN_182FE761E
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE761E:

		if (local16 == 0)
            goto INSN_182FE7667
        endif

		if ( != 7)
            goto INSN_182FE7638
        endif

		INSN_182FE7638:

		INSN_182FE7667:

		if (local15 == 0)
            goto INSN_182FE787C
        endif
		System.Int64 local21 = 0xFFFF

		if (local14.method_info == local21)
            goto INSN_182FE7638
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local15 != 1)
            goto INSN_182FE7638
        endif

		if ( == 0)
            goto INSN_182FE7638
        endif

		if (constant12 == 0)
            goto INSN_182FE777C
        endif

		if (constant12 == 0)
            goto INSN_182FE7769
        endif
		ulong local23 = 0

		if (local23 >= local25)
            goto INSN_182FE76F7
        endif
		local23 += local23

		if (local23 == local25)
            goto INSN_182FE774D
        endif
		local23 += 1

		INSN_182FE76F7:
		  = local23.

		INSN_182FE774D:
		dsp_state += dsp_state
		 += 312
		 += constant17

		INSN_182FE7769:
		 += 20
		 += constant20
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE777C:

		if (constant21 == 0)
            goto INSN_182FE782F
        endif
		ulong local30 = 0

		if (local30 >= local31)
            goto INSN_182FE77C9
        endif
		local30 += local30

		if (local30 == local31)
            goto INSN_182FE7813
        endif
		local30 += 1

		INSN_182FE77C9:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE7813:
		sourceSpeakerMode += sourceSpeakerMode
		 += 312
		 += constant23

		INSN_182FE782F:

		INSN_182FE787C:
		local9 += 1
		return constant25

		INSN_182FE790E:
		return constant26



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMSTEREOMATRIX_FUNC
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Int32 sourceSpeakerMode, System.Single pan, System.Single lowFrequencyGain, System.Single overallGain, System.Int32 matrixHop, System.IntPtr matrix, System.AsyncCallback callback, System.Object object)
		ulong local10 = 0
		return local10



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_SUMSTEREOMATRIX_FUNC
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


