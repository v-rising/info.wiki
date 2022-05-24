Type: DSP_READCALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_READCALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_READCALLBACK
	FMOD.RESULT Invoke(FMOD.DSP_STATE& dsp_state, System.IntPtr inbuffer, System.IntPtr outbuffer, System.UInt32 length, System.Int32 inchannels, System.Int32& outchannels)
		System.Delegate[] delegates = this.delegates
		ulong local8 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local10 = 1
		endif
        

		if (local10 == 0)
            goto INSN_1815CDA29
        endif
		System.Int64 local12 = 0xFFFF
		System.Delegate local13 = delegates[1]
		System.Delegate local14 = delegates[0]

		if (local13.method_info != local12)
            goto INSN_1815CD74E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815CD74E:

		if (local15 == 0)
            goto INSN_1815CD799
        endif

		if ( != 6)
            goto INSN_1815CD76D
        endif

		INSN_1815CD76D:

		INSN_1815CD799:

		if (local14 == 0)
            goto INSN_1815CD9B2
        endif
		System.Int64 local19 = 0xFFFF

		if (local13.method_info == local19)
            goto INSN_1815CD76D
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local14 != 1)
            goto INSN_1815CD76D
        endif

		if (constant15 == 0)
            goto INSN_1815CD8B9
        endif

		if (constant15 == 0)
            goto INSN_1815CD8A6
        endif
		ulong local21 = 0

		if (local21 >= local23)
            goto INSN_1815CD837
        endif
		local21 += local21

		if (local21 == local23)
            goto INSN_1815CD88A
        endif
		local21 += 1

		INSN_1815CD837:
		  = local21.

		INSN_1815CD88A:
		 += constant23
		 += 312
		 += constant20

		INSN_1815CD8A6:
		 += 20
		 += constant22
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CD8B9:

		if (constant25 == 0)
            goto INSN_1815CD96A
        endif
		ulong local27 = 0

		if (local27 >= local28)
            goto INSN_1815CD907
        endif
		local27 += local27

		if (local27 == local28)
            goto INSN_1815CD94E
        endif
		local27 += 1

		INSN_1815CD907:
		  = local27.

		INSN_1815CD94E:
		 += constant30
		 += 312
		 += constant27

		INSN_1815CD96A:

		INSN_1815CD9B2:
		 += 18446744073709551600
		local8 += 1
		return constant29

		INSN_1815CDA29:
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_READCALLBACK
	System.IAsyncResult BeginInvoke(FMOD.DSP_STATE& dsp_state, System.IntPtr inbuffer, System.IntPtr outbuffer, System.UInt32 length, System.Int32 inchannels, System.Int32& outchannels, System.AsyncCallback callback, System.Object object)
		ulong local9 = 0
		return local9



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_READCALLBACK
	FMOD.RESULT EndInvoke(FMOD.DSP_STATE& dsp_state, System.Int32& outchannels, System.IAsyncResult result)
		local4 = result
		return local4
		throw new System.NullReferenceException()


