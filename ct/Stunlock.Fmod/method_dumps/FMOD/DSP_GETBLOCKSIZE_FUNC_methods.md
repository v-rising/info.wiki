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
            goto INSN_182FE4B01
        endif
		System.Int64 local8 = 0xFFFF
		System.Delegate local9 = delegates[1]
		System.Delegate local10 = delegates[0]

		if (local9.method_info != local8)
            goto INSN_182FE48CE
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE48CE:

		if (local11 == 0)
            goto INSN_182FE48FB
        endif

		if ( != 2)
            goto INSN_182FE48E8
        endif

		INSN_182FE48E8:

		INSN_182FE48FB:

		if (local10 == 0)
            goto INSN_182FE4AC2
        endif
		System.Int64 local12 = 0xFFFF

		if (local9.method_info == local12)
            goto INSN_182FE48E8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local10 != 1)
            goto INSN_182FE48E8
        endif

		if ( == 0)
            goto INSN_182FE48E8
        endif

		if (constant8 == 0)
            goto INSN_182FE4A0F
        endif

		if (constant8 == 0)
            goto INSN_182FE49DA
        endif
		ulong local14 = 0

		if (local14 >= local16)
            goto INSN_182FE4987
        endif
		local14 += local14

		if (local14 == local16)
            goto INSN_182FE49BE
        endif
		local14 += 1

		INSN_182FE4987:
		  = local14.

		INSN_182FE49BE:
		dsp_state += dsp_state
		 += 312
		 += constant13

		INSN_182FE49DA:
		 += 20
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE4A0F:

		if (constant17 == 0)
            goto INSN_182FE4A98
        endif
		ulong local17 = 0

		if (local17 >= local18)
            goto INSN_182FE4A57
        endif
		local17 += local17

		if (local17 == local18)
            goto INSN_182FE4A7C
        endif
		local17 += 1

		INSN_182FE4A57:
		  = local17.

		INSN_182FE4A7C:
		dsp_state += dsp_state
		 += 312
		 += constant20

		INSN_182FE4A98:
		 += constant22

		[instruction error - managed method being called is null]

		INSN_182FE4AC2:
		local4 += 1
		System.Int64 local19 = 0xFFFF
		return constant23

		INSN_182FE4B01:
		return local19



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETBLOCKSIZE_FUNC
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.UInt32& blocksize, System.AsyncCallback callback, System.Object object)

		if (constant1 == 0)
		endif
        
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_GETBLOCKSIZE_FUNC
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.UInt32& blocksize, System.IAsyncResult result)
		local4 = result
		return local4
		throw new System.NullReferenceException()


