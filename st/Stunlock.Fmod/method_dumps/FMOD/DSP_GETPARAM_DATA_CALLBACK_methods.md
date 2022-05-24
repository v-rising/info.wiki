Type: DSP_GETPARAM_DATA_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETPARAM_DATA_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETPARAM_DATA_CALLBACK
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Int32 index, System.IntPtr& data, System.UInt32& length, System.IntPtr valuestr)
		System.Delegate[] delegates = this.delegates
		ulong local7 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local9 = 1
		endif
        

		if (local9 == 0)
            goto INSN_1815CA32F
        endif
		System.Int64 local11 = 0xFFFF
		System.Delegate local12 = delegates[1]
		System.Delegate local13 = delegates[0]

		if (local12.method_info != local11)
            goto INSN_1815CA09E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815CA09E:

		if (local14 == 0)
            goto INSN_1815CA0DA
        endif

		if ( != 5)
            goto INSN_1815CA0B8
        endif

		INSN_1815CA0B8:

		INSN_1815CA0DA:

		if (local13 == 0)
            goto INSN_1815CA2CB
        endif
		System.Int64 local17 = 0xFFFF

		if (local12.method_info == local17)
            goto INSN_1815CA0B8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local13 != 1)
            goto INSN_1815CA0B8
        endif

		if (constant12 == 0)
            goto INSN_1815CA1EF
        endif

		if (constant12 == 0)
            goto INSN_1815CA1DC
        endif
		ulong local19 = 0

		if (local19 >= local21)
            goto INSN_1815CA177
        endif
		local19 += local19

		if (local19 == local21)
            goto INSN_1815CA1C0
        endif
		local19 += 1

		INSN_1815CA177:
		  = local19.

		INSN_1815CA1C0:
		 += constant19
		 += 312
		 += constant17

		INSN_1815CA1DC:
		 += 20
		 += constant19
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CA1EF:

		if (constant21 == 0)
            goto INSN_1815CA28D
        endif
		ulong local24 = 0

		if (local24 >= local25)
            goto INSN_1815CA237
        endif
		local24 += local24

		if (local24 == local25)
            goto INSN_1815CA271
        endif
		local24 += 1

		INSN_1815CA237:
		  = local24.

		INSN_1815CA271:
		 += constant25
		 += 312
		 += constant23

		INSN_1815CA28D:

		INSN_1815CA2CB:
		local7 += 1
		return constant25

		INSN_1815CA32F:
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETPARAM_DATA_CALLBACK
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Int32 index, System.IntPtr& data, System.UInt32& length, System.IntPtr valuestr, System.AsyncCallback callback, System.Object object)
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETPARAM_DATA_CALLBACK
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.IntPtr& data, System.UInt32& length, System.IAsyncResult result)
		return 
		throw new System.NullReferenceException()


