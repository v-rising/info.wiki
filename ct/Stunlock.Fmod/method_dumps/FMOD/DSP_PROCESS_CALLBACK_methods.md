Type: DSP_PROCESS_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PROCESS_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PROCESS_CALLBACK
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.UInt32 length, FMOD.DSP_BUFFER_ARRAY& inbufferarray, FMOD.DSP_BUFFER_ARRAY& outbufferarray, System.Boolean inputsidle, FMOD.DSP_PROCESS_OPERATION op)
		System.Delegate[] delegates = this.delegates
		ulong local8 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local10 = 1
		endif
        

		if (local10 == 0)
            goto INSN_182FE8E26
        endif
		System.Int64 local12 = 0xFFFF
		System.Delegate local13 = delegates[1]
		System.Delegate local14 = delegates[0]

		if (local13.method_info != local12)
            goto INSN_182FE8B4E
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE8B4E:

		if (local15 == 0)
            goto INSN_182FE8B99
        endif

		if ( != 6)
            goto INSN_182FE8B6D
        endif

		INSN_182FE8B6D:

		INSN_182FE8B99:

		if (local14 == 0)
            goto INSN_182FE8DB0
        endif
		System.Int64 local19 = 0xFFFF

		if (local13.method_info == local19)
            goto INSN_182FE8B6D
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local14 != 1)
            goto INSN_182FE8B6D
        endif

		if (constant15 == 0)
            goto INSN_182FE8CB8
        endif

		if (constant15 == 0)
            goto INSN_182FE8CA5
        endif
		ulong local21 = 0

		if (local21 >= local23)
            goto INSN_182FE8C37
        endif
		local21 += local21

		if (local21 == local23)
            goto INSN_182FE8C89
        endif
		local21 += 1

		INSN_182FE8C37:
		  = local21.

		INSN_182FE8C89:
		 += constant23
		 += 312
		 += constant20

		INSN_182FE8CA5:
		 += 20
		 += constant22
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE8CB8:

		if (constant25 == 0)
            goto INSN_182FE8D69
        endif
		ulong local27 = 0

		if (local27 >= local28)
            goto INSN_182FE8D07
        endif
		local27 += local27

		if (local27 == local28)
            goto INSN_182FE8D4D
        endif
		local27 += 1

		INSN_182FE8D07:
		  = local27.

		INSN_182FE8D4D:
		 += constant30
		 += 312
		 += constant27

		INSN_182FE8D69:

		INSN_182FE8DB0:
		 += 18446744073709551600
		local8 += 1
		return constant29

		INSN_182FE8E26:
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PROCESS_CALLBACK
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.UInt32 length, FMOD.DSP_BUFFER_ARRAY& inbufferarray, FMOD.DSP_BUFFER_ARRAY& outbufferarray, System.Boolean inputsidle, FMOD.DSP_PROCESS_OPERATION op, System.AsyncCallback callback, System.Object object)
		ulong local9 = 0
		return local9



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PROCESS_CALLBACK
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, FMOD.DSP_BUFFER_ARRAY& inbufferarray, FMOD.DSP_BUFFER_ARRAY& outbufferarray, System.IAsyncResult result)
		return 
		throw new System.NullReferenceException()


