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
            goto INSN_182FE5770
        endif
		System.Int64 local10 = 0xFFFF
		System.Delegate local11 = delegates[1]
		System.Delegate local12 = delegates[0]

		if (local11.method_info != local10)
            goto INSN_182FE54FE
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE54FE:

		if (local13 == 0)
            goto INSN_182FE5535
        endif

		if ( != 4)
            goto INSN_182FE5518
        endif

		INSN_182FE5518:

		INSN_182FE5535:

		if (local12 == 0)
            goto INSN_182FE5711
        endif
		System.Int64 local15 = 0xFFFF

		if (local11.method_info == local15)
            goto INSN_182FE5518
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local12 != 1)
            goto INSN_182FE5518
        endif

		if ( == 0)
            goto INSN_182FE5518
        endif

		if (constant9 == 0)
            goto INSN_182FE563A
        endif

		if (constant9 == 0)
            goto INSN_182FE5627
        endif
		ulong local17 = 0

		if (local17 >= local19)
            goto INSN_182FE55C7
        endif
		local17 += local17

		if (local17 == local19)
            goto INSN_182FE560B
        endif
		local17 += 1

		INSN_182FE55C7:
		  = local17.

		INSN_182FE560B:
		dsp_state += dsp_state
		 += 312
		 += constant14

		INSN_182FE5627:
		 += 20
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE563A:

		if (constant18 == 0)
            goto INSN_182FE56D8
        endif
		ulong local21 = 0

		if (local21 >= local22)
            goto INSN_182FE5687
        endif
		local21 += local21

		if (local21 == local22)
            goto INSN_182FE56BC
        endif
		local21 += 1

		INSN_182FE5687:
		  = local21.

		INSN_182FE56BC:
		dsp_state += dsp_state
		 += 312
		 += constant20

		INSN_182FE56D8:

		INSN_182FE5711:
		local6 += 1
		return constant22

		INSN_182FE5770:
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


