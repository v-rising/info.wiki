Type: DSP_GETBLOCKSIZE_FUNC


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETBLOCKSIZE_FUNC
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETBLOCKSIZE_FUNC
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.UInt32& blocksize)
		System.Delegate[] delegates = this.delegates
		ulong local4 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        

		if (local6 == 0)
            goto INSN_1815C9211
        endif
		System.Int64 local8 = 0xFFFF
		System.Delegate local9 = delegates[1]
		System.Delegate local10 = delegates[0]

		if (local9.method_info != local8)
            goto INSN_1815C8FDE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815C8FDE:

		if (local11 == 0)
            goto INSN_1815C900B
        endif

		if ( != 2)
            goto INSN_1815C8FF8
        endif

		INSN_1815C8FF8:

		INSN_1815C900B:

		if (local10 == 0)
            goto INSN_1815C91D2
        endif
		System.Int64 local12 = 0xFFFF

		if (local9.method_info == local12)
            goto INSN_1815C8FF8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local10 != 1)
            goto INSN_1815C8FF8
        endif

		if ( == 0)
            goto INSN_1815C8FF8
        endif

		if (constant8 == 0)
            goto INSN_1815C911F
        endif

		if (constant8 == 0)
            goto INSN_1815C90EA
        endif
		ulong local14 = 0

		if (local14 >= local16)
            goto INSN_1815C9097
        endif
		local14 += local14

		if (local14 == local16)
            goto INSN_1815C90CE
        endif
		local14 += 1

		INSN_1815C9097:
		  = local14.

		INSN_1815C90CE:
		dsp_state += dsp_state
		 += 312
		 += constant13

		INSN_1815C90EA:
		 += 20
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815C911F:

		if (constant17 == 0)
            goto INSN_1815C91A8
        endif
		ulong local17 = 0

		if (local17 >= local18)
            goto INSN_1815C9167
        endif
		local17 += local17

		if (local17 == local18)
            goto INSN_1815C918C
        endif
		local17 += 1

		INSN_1815C9167:
		  = local17.

		INSN_1815C918C:
		dsp_state += dsp_state
		 += 312
		 += constant20

		INSN_1815C91A8:
		 += constant22

		[instruction error - managed method being called is null]

		INSN_1815C91D2:
		local4 += 1
		System.Int64 local19 = 0xFFFF
		return constant23

		INSN_1815C9211:
		return local19



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETBLOCKSIZE_FUNC
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.UInt32& blocksize, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETBLOCKSIZE_FUNC
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.UInt32& blocksize, System.IAsyncResult result)
		local4 = result
		return local4
		throw new System.NullReferenceException()


