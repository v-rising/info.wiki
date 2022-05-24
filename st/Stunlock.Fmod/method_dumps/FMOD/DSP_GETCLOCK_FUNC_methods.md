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
            goto INSN_1815C96A0
        endif
		System.Int64 local10 = 0xFFFF
		System.Delegate local11 = delegates[1]
		System.Delegate local12 = delegates[0]

		if (local11.method_info != local10)
            goto INSN_1815C942E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815C942E:

		if (local13 == 0)
            goto INSN_1815C9465
        endif

		if ( != 4)
            goto INSN_1815C9448
        endif

		INSN_1815C9448:

		INSN_1815C9465:

		if (local12 == 0)
            goto INSN_1815C9641
        endif
		System.Int64 local15 = 0xFFFF

		if (local11.method_info == local15)
            goto INSN_1815C9448
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local12 != 1)
            goto INSN_1815C9448
        endif

		if ( == 0)
            goto INSN_1815C9448
        endif

		if (constant9 == 0)
            goto INSN_1815C956A
        endif

		if (constant9 == 0)
            goto INSN_1815C9557
        endif
		ulong local17 = 0

		if (local17 >= local19)
            goto INSN_1815C94F7
        endif
		local17 += local17

		if (local17 == local19)
            goto INSN_1815C953B
        endif
		local17 += 1

		INSN_1815C94F7:
		  = local17.

		INSN_1815C953B:
		dsp_state += dsp_state
		 += 312
		 += constant14

		INSN_1815C9557:
		 += 20
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815C956A:

		if (constant18 == 0)
            goto INSN_1815C9608
        endif
		ulong local21 = 0

		if (local21 >= local22)
            goto INSN_1815C95B7
        endif
		local21 += local21

		if (local21 == local22)
            goto INSN_1815C95EC
        endif
		local21 += 1

		INSN_1815C95B7:
		  = local21.

		INSN_1815C95EC:
		dsp_state += dsp_state
		 += 312
		 += constant20

		INSN_1815C9608:

		INSN_1815C9641:
		local6 += 1
		return constant22

		INSN_1815C96A0:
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


