Type: DSP_PAN_GETROLLOFFGAIN_FUNC


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_GETROLLOFFGAIN_FUNC
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_GETROLLOFFGAIN_FUNC
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, FMOD.DSP_PAN_3D_ROLLOFF_TYPE rolloff, System.Single distance, System.Single mindistance, System.Single maxdistance, System.Single& gain)
		System.Delegate[] delegates = this.delegates
		System.Int32 local8 = rolloff.value__
		ulong local9 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local11 = 1
		endif
        

		if (local11 == 0)
            goto INSN_1815CB0D6
        endif
		System.Int64 local13 = 0xFFFF
		System.Delegate local14 = delegates[1]
		System.Delegate local15 = delegates[0]

		if (local14.method_info != local13)
            goto INSN_1815CAE1E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815CAE1E:

		if (local16 == 0)
            goto INSN_1815CAE62
        endif

		if ( != 6)
            goto INSN_1815CAE38
        endif

		INSN_1815CAE38:

		INSN_1815CAE62:

		if (local15 == 0)
            goto INSN_1815CB072
        endif
		System.Int64 local20 = 0xFFFF

		if (local14.method_info == local20)
            goto INSN_1815CAE38
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local15 != 1)
            goto INSN_1815CAE38
        endif

		if ( == 0)
            goto INSN_1815CAE38
        endif

		if (constant11 == 0)
            goto INSN_1815CAF77
        endif

		if (constant11 == 0)
            goto INSN_1815CAF64
        endif
		ulong local22 = 0

		if (local22 >= local24)
            goto INSN_1815CAEF7
        endif
		local22 += local22

		if (local22 == local24)
            goto INSN_1815CAF48
        endif
		local22 += 1

		INSN_1815CAEF7:
		  = local22.

		INSN_1815CAF48:
		dsp_state += dsp_state
		 += 312
		 += constant16

		INSN_1815CAF64:
		 += 20
		 += constant19
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CAF77:

		if (constant20 == 0)
            goto INSN_1815CB02A
        endif
		ulong local28 = 0

		if (local28 >= local29)
            goto INSN_1815CAFC9
        endif
		local28 += local28

		if (local28 == local29)
            goto INSN_1815CB00E
        endif
		local28 += 1

		INSN_1815CAFC9:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CB00E:
		local8 += local8
		 += 312
		 += constant22

		INSN_1815CB02A:

		INSN_1815CB072:
		local9 += 1

		INSN_1815CB0D6:
		return local8



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_GETROLLOFFGAIN_FUNC
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, FMOD.DSP_PAN_3D_ROLLOFF_TYPE rolloff, System.Single distance, System.Single mindistance, System.Single maxdistance, System.Single& gain, System.AsyncCallback callback, System.Object object)
		ulong local9 = 0
		return local9



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PAN_GETROLLOFFGAIN_FUNC
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.Single& gain, System.IAsyncResult result)
		local4 = result
		return local4
		throw new System.NullReferenceException()


