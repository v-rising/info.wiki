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
            goto INSN_182FE5C1F
        endif
		System.Int64 local11 = 0xFFFF
		System.Delegate local12 = delegates[1]
		System.Delegate local13 = delegates[0]

		if (local12.method_info != local11)
            goto INSN_182FE598E
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE598E:

		if (local14 == 0)
            goto INSN_182FE59CA
        endif

		if ( != 5)
            goto INSN_182FE59A8
        endif

		INSN_182FE59A8:

		INSN_182FE59CA:

		if (local13 == 0)
            goto INSN_182FE5BBB
        endif
		System.Int64 local17 = 0xFFFF

		if (local12.method_info == local17)
            goto INSN_182FE59A8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local13 != 1)
            goto INSN_182FE59A8
        endif

		if (constant12 == 0)
            goto INSN_182FE5ADF
        endif

		if (constant12 == 0)
            goto INSN_182FE5ACC
        endif
		ulong local19 = 0

		if (local19 >= local21)
            goto INSN_182FE5A67
        endif
		local19 += local19

		if (local19 == local21)
            goto INSN_182FE5AB0
        endif
		local19 += 1

		INSN_182FE5A67:
		  = local19.

		INSN_182FE5AB0:
		 += constant19
		 += 312
		 += constant17

		INSN_182FE5ACC:
		 += 20
		 += constant19
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE5ADF:

		if (constant21 == 0)
            goto INSN_182FE5B7D
        endif
		ulong local24 = 0

		if (local24 >= local25)
            goto INSN_182FE5B27
        endif
		local24 += local24

		if (local24 == local25)
            goto INSN_182FE5B61
        endif
		local24 += 1

		INSN_182FE5B27:
		  = local24.

		INSN_182FE5B61:
		 += constant25
		 += 312
		 += constant23

		INSN_182FE5B7D:

		INSN_182FE5BBB:
		local7 += 1
		return constant25

		INSN_182FE5C1F:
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


