Type: DSP_SETPARAM_DATA_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_DATA_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_DATA_CALLBACK
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Int32 index, System.IntPtr data, System.UInt32 length)
		System.Delegate[] delegates = this.delegates
		ulong local6 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local8 = 1
		endif
        

		if (local8 == 0)
            goto INSN_1815CE640
        endif
		System.Int64 local10 = 0xFFFF
		System.Delegate local11 = delegates[1]
		System.Delegate local12 = delegates[0]

		if (local11.method_info != local10)
            goto INSN_1815CE3CE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815CE3CE:

		if (local13 == 0)
            goto INSN_1815CE405
        endif

		if ( != 4)
            goto INSN_1815CE3E8
        endif

		INSN_1815CE3E8:

		INSN_1815CE405:

		if (local12 == 0)
            goto INSN_1815CE5E1
        endif
		System.Int64 local15 = 0xFFFF

		if (local11.method_info == local15)
            goto INSN_1815CE3E8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local12 != 1)
            goto INSN_1815CE3E8
        endif

		if ( == 0)
            goto INSN_1815CE3E8
        endif

		if (constant9 == 0)
            goto INSN_1815CE50A
        endif

		if (constant9 == 0)
            goto INSN_1815CE4F7
        endif
		ulong local17 = 0

		if (local17 >= local19)
            goto INSN_1815CE497
        endif
		local17 += local17

		if (local17 == local19)
            goto INSN_1815CE4DB
        endif
		local17 += 1

		INSN_1815CE497:
		  = local17.

		INSN_1815CE4DB:
		dsp_state += dsp_state
		 += 312
		 += constant14

		INSN_1815CE4F7:
		 += 20
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CE50A:

		if (constant18 == 0)
            goto INSN_1815CE5A8
        endif
		ulong local21 = 0

		if (local21 >= local22)
            goto INSN_1815CE557
        endif
		local21 += local21

		if (local21 == local22)
            goto INSN_1815CE58C
        endif
		local21 += 1

		INSN_1815CE557:
		  = local21.

		INSN_1815CE58C:
		dsp_state += dsp_state
		 += 312
		 += constant20

		INSN_1815CE5A8:

		INSN_1815CE5E1:
		local6 += 1
		return constant22

		INSN_1815CE640:
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_DATA_CALLBACK
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Int32 index, System.IntPtr data, System.UInt32 length, System.AsyncCallback callback, System.Object object)
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SETPARAM_DATA_CALLBACK
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


