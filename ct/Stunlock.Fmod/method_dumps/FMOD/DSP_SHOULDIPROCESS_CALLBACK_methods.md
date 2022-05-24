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
            goto INSN_182FEAF2C
        endif
		System.Int64 local12 = 0xFFFF
		System.Delegate local13 = delegates[1]
		System.Delegate local14 = delegates[0]

		if (local13.method_info != local12)
            goto INSN_182FEAC4E
        endif
		throw new System.ExecutionEngineException()

		INSN_182FEAC4E:

		if (local15 == 0)
            goto INSN_182FEAC9A
        endif

		if ( != 6)
            goto INSN_182FEAC6D
        endif

		INSN_182FEAC6D:

		INSN_182FEAC9A:

		if (local14 == 0)
            goto INSN_182FEAEB4
        endif
		System.Int64 local19 = 0xFFFF

		if (local13.method_info == local19)
            goto INSN_182FEAC6D
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local14 != 1)
            goto INSN_182FEAC6D
        endif

		if (constant15 == 0)
            goto INSN_182FEADBA
        endif

		if (constant15 == 0)
            goto INSN_182FEADA7
        endif
		ulong local21 = 0

		if (local21 >= local23)
            goto INSN_182FEAD37
        endif
		local21 += local21

		if (local21 == local23)
            goto INSN_182FEAD8B
        endif
		local21 += 1

		INSN_182FEAD37:
		  = local21.

		INSN_182FEAD8B:
		 += constant23
		 += 312
		 += constant20

		INSN_182FEADA7:
		 += 20
		 += constant22
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FEADBA:

		if (constant25 == 0)
            goto INSN_182FEAE6B
        endif
		ulong local27 = 0

		if (local27 >= local28)
            goto INSN_182FEAE07
        endif
		local27 += local27

		if (local27 == local28)
            goto INSN_182FEAE4F
        endif
		local27 += 1

		INSN_182FEAE07:
		  = local27.

		INSN_182FEAE4F:
		 += constant30
		 += 312
		 += constant27

		INSN_182FEAE6B:

		INSN_182FEAEB4:
		 += 18446744073709551600
		local8 += 1
		return constant29

		INSN_182FEAF2C:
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


