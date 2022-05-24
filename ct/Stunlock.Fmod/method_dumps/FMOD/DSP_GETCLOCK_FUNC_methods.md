Type: DSP_GETCLOCK_FUNC


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETCLOCK_FUNC
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETCLOCK_FUNC
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.UInt64& clock, System.UInt32& offset, System.UInt32& length)
		System.Delegate[] delegates = this.delegates
		ulong local6 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local8 = 1
		endif
        

		if (local8 == 0)
            goto INSN_182FE4F90
        endif
		System.Int64 local10 = 0xFFFF
		System.Delegate local11 = delegates[1]
		System.Delegate local12 = delegates[0]

		if (local11.method_info != local10)
            goto INSN_182FE4D1E
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE4D1E:

		if (local13 == 0)
            goto INSN_182FE4D55
        endif

		if ( != 4)
            goto INSN_182FE4D38
        endif

		INSN_182FE4D38:

		INSN_182FE4D55:

		if (local12 == 0)
            goto INSN_182FE4F31
        endif
		System.Int64 local15 = 0xFFFF

		if (local11.method_info == local15)
            goto INSN_182FE4D38
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local12 != 1)
            goto INSN_182FE4D38
        endif

		if ( == 0)
            goto INSN_182FE4D38
        endif

		if (constant9 == 0)
            goto INSN_182FE4E5A
        endif

		if (constant9 == 0)
            goto INSN_182FE4E47
        endif
		ulong local17 = 0

		if (local17 >= local19)
            goto INSN_182FE4DE7
        endif
		local17 += local17

		if (local17 == local19)
            goto INSN_182FE4E2B
        endif
		local17 += 1

		INSN_182FE4DE7:
		  = local17.

		INSN_182FE4E2B:
		dsp_state += dsp_state
		 += 312
		 += constant14

		INSN_182FE4E47:
		 += 20
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE4E5A:

		if (constant18 == 0)
            goto INSN_182FE4EF8
        endif
		ulong local21 = 0

		if (local21 >= local22)
            goto INSN_182FE4EA7
        endif
		local21 += local21

		if (local21 == local22)
            goto INSN_182FE4EDC
        endif
		local21 += 1

		INSN_182FE4EA7:
		  = local21.

		INSN_182FE4EDC:
		dsp_state += dsp_state
		 += 312
		 += constant20

		INSN_182FE4EF8:

		INSN_182FE4F31:
		local6 += 1
		return constant22

		INSN_182FE4F90:
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETCLOCK_FUNC
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.UInt64& clock, System.UInt32& offset, System.UInt32& length, System.AsyncCallback callback, System.Object object)
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETCLOCK_FUNC
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.UInt64& clock, System.UInt32& offset, System.UInt32& length, System.IAsyncResult result)
		return constant1
		throw new System.NullReferenceException()


