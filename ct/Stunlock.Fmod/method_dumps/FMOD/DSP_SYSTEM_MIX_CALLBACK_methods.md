Type: DSP_SYSTEM_MIX_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SYSTEM_MIX_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SYSTEM_MIX_CALLBACK
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Int32 stage)
		System.Delegate[] delegates = this.delegates
		ulong local4 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        

		if (local6 == 0)
            goto INSN_182FEAA21
        endif
		System.Int64 local8 = 0xFFFF
		System.Delegate local9 = delegates[1]
		System.Delegate local10 = delegates[0]

		if (local9.method_info != local8)
            goto INSN_182FEA7EE
        endif
		throw new System.ExecutionEngineException()

		INSN_182FEA7EE:

		if (local11 == 0)
            goto INSN_182FEA81B
        endif

		if ( != 2)
            goto INSN_182FEA808
        endif

		INSN_182FEA808:

		INSN_182FEA81B:

		if (local10 == 0)
            goto INSN_182FEA9E2
        endif
		System.Int64 local12 = 0xFFFF

		if (local9.method_info == local12)
            goto INSN_182FEA808
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local10 != 1)
            goto INSN_182FEA808
        endif

		if ( == 0)
            goto INSN_182FEA808
        endif

		if (constant8 == 0)
            goto INSN_182FEA92F
        endif

		if (constant8 == 0)
            goto INSN_182FEA8FA
        endif
		ulong local14 = 0

		if (local14 >= local16)
            goto INSN_182FEA8A7
        endif
		local14 += local14

		if (local14 == local16)
            goto INSN_182FEA8DE
        endif
		local14 += 1

		INSN_182FEA8A7:
		  = local14.

		INSN_182FEA8DE:
		dsp_state += dsp_state
		 += 312
		 += constant13

		INSN_182FEA8FA:
		 += 20
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FEA92F:

		if (constant17 == 0)
            goto INSN_182FEA9B8
        endif
		ulong local17 = 0

		if (local17 >= local18)
            goto INSN_182FEA977
        endif
		local17 += local17

		if (local17 == local18)
            goto INSN_182FEA99C
        endif
		local17 += 1

		INSN_182FEA977:
		  = local17.

		INSN_182FEA99C:
		dsp_state += dsp_state
		 += 312
		 += constant20

		INSN_182FEA9B8:
		 += constant22

		[instruction error - managed method being called is null]

		INSN_182FEA9E2:
		local4 += 1
		System.Int64 local19 = 0xFFFF
		return constant23

		INSN_182FEAA21:
		return local19



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SYSTEM_MIX_CALLBACK
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Int32 stage, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SYSTEM_MIX_CALLBACK
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


