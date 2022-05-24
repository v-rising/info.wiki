Type: DSP_SHOULDIPROCESS_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SHOULDIPROCESS_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SHOULDIPROCESS_CALLBACK
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.Boolean inputsidle, System.UInt32 length, FMOD.CHANNELMASK inmask, System.Int32 inchannels, FMOD.SPEAKERMODE speakermode)
		System.Delegate[] delegates = this.delegates
		ulong local8 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local10 = 1
		endif
        

		if (local10 == 0)
            goto INSN_1815CF63C
        endif
		System.Int64 local12 = 0xFFFF
		System.Delegate local13 = delegates[1]
		System.Delegate local14 = delegates[0]

		if (local13.method_info != local12)
            goto INSN_1815CF35E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815CF35E:

		if (local15 == 0)
            goto INSN_1815CF3AA
        endif

		if ( != 6)
            goto INSN_1815CF37D
        endif

		INSN_1815CF37D:

		INSN_1815CF3AA:

		if (local14 == 0)
            goto INSN_1815CF5C4
        endif
		System.Int64 local19 = 0xFFFF

		if (local13.method_info == local19)
            goto INSN_1815CF37D
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local14 != 1)
            goto INSN_1815CF37D
        endif

		if (constant15 == 0)
            goto INSN_1815CF4CA
        endif

		if (constant15 == 0)
            goto INSN_1815CF4B7
        endif
		ulong local21 = 0

		if (local21 >= local23)
            goto INSN_1815CF447
        endif
		local21 += local21

		if (local21 == local23)
            goto INSN_1815CF49B
        endif
		local21 += 1

		INSN_1815CF447:
		  = local21.

		INSN_1815CF49B:
		 += constant23
		 += 312
		 += constant20

		INSN_1815CF4B7:
		 += 20
		 += constant22
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CF4CA:

		if (constant25 == 0)
            goto INSN_1815CF57B
        endif
		ulong local27 = 0

		if (local27 >= local28)
            goto INSN_1815CF517
        endif
		local27 += local27

		if (local27 == local28)
            goto INSN_1815CF55F
        endif
		local27 += 1

		INSN_1815CF517:
		  = local27.

		INSN_1815CF55F:
		 += constant30
		 += 312
		 += constant27

		INSN_1815CF57B:

		INSN_1815CF5C4:
		 += 18446744073709551600
		local8 += 1
		return constant29

		INSN_1815CF63C:
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SHOULDIPROCESS_CALLBACK
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.Boolean inputsidle, System.UInt32 length, FMOD.CHANNELMASK inmask, System.Int32 inchannels, FMOD.SPEAKERMODE speakermode, System.AsyncCallback callback, System.Object object)
		ulong local9 = 0
		return local9



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_SHOULDIPROCESS_CALLBACK
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


