Type: DSP_GETPARAM_FLOAT_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETPARAM_FLOAT_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETPARAM_FLOAT_CALLBACK
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Int32 index, System.Single& value, System.IntPtr valuestr)
		System.Delegate[] delegates = this.delegates
		ulong local6 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local8 = 1
		endif
        

		if (local8 == 0)
            goto INSN_1815C9E80
        endif
		System.Int64 local10 = 0xFFFF
		System.Delegate local11 = delegates[1]
		System.Delegate local12 = delegates[0]

		if (local11.method_info != local10)
            goto INSN_1815C9C0E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815C9C0E:

		if (local13 == 0)
            goto INSN_1815C9C45
        endif

		if ( != 4)
            goto INSN_1815C9C28
        endif

		INSN_1815C9C28:

		INSN_1815C9C45:

		if (local12 == 0)
            goto INSN_1815C9E21
        endif
		System.Int64 local15 = 0xFFFF

		if (local11.method_info == local15)
            goto INSN_1815C9C28
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local12 != 1)
            goto INSN_1815C9C28
        endif

		if ( == 0)
            goto INSN_1815C9C28
        endif

		if (constant9 == 0)
            goto INSN_1815C9D4A
        endif

		if (constant9 == 0)
            goto INSN_1815C9D37
        endif
		ulong local17 = 0

		if (local17 >= local19)
            goto INSN_1815C9CD7
        endif
		local17 += local17

		if (local17 == local19)
            goto INSN_1815C9D1B
        endif
		local17 += 1

		INSN_1815C9CD7:
		  = local17.

		INSN_1815C9D1B:
		dsp_state += dsp_state
		 += 312
		 += constant14

		INSN_1815C9D37:
		 += 20
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815C9D4A:

		if (constant18 == 0)
            goto INSN_1815C9DE8
        endif
		ulong local21 = 0

		if (local21 >= local22)
            goto INSN_1815C9D97
        endif
		local21 += local21

		if (local21 == local22)
            goto INSN_1815C9DCC
        endif
		local21 += 1

		INSN_1815C9D97:
		  = local21.

		INSN_1815C9DCC:
		dsp_state += dsp_state
		 += 312
		 += constant20

		INSN_1815C9DE8:

		INSN_1815C9E21:
		local6 += 1
		return constant22

		INSN_1815C9E80:
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETPARAM_FLOAT_CALLBACK
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Int32 index, System.Single& value, System.IntPtr valuestr, System.AsyncCallback callback, System.Object object)
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETPARAM_FLOAT_CALLBACK
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.Single& value, System.IAsyncResult result)
		local4 = result
		return local4
		throw new System.NullReferenceException()


