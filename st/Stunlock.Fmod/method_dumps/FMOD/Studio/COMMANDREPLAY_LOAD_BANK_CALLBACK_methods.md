Type: COMMANDREPLAY_LOAD_BANK_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.Studio.COMMANDREPLAY_LOAD_BANK_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.COMMANDREPLAY_LOAD_BANK_CALLBACK
	FMOD.RESULT Invoke(System.IntPtr replay, System.Int32 commandindex, System.Guid bankguid, System.IntPtr bankfilename, FMOD.Studio.LOAD_BANK_FLAGS flags, System.IntPtr& bank, System.IntPtr userdata)
		System.Delegate[] delegates = this.delegates
		ulong local9 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local11 = 1
		endif
        

		if (local11 == 0)
            goto INSN_1815B7FAC
        endif
		System.Int64 local13 = 0xFFFF
		System.Delegate local14 = delegates[1]
		System.Delegate local15 = delegates[0]

		if (local14.method_info != local13)
            goto INSN_1815B7C0E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815B7C0E:

		if (local16 == 0)
            goto INSN_1815B7C5F
        endif

		if ( != 7)
            goto INSN_1815B7F16
        endif

		INSN_1815B7C5F:

		if (local15 == 0)
            goto INSN_1815B7F0D
        endif
		System.Int64 local21 = 0xFFFF

		if (local14.method_info == local21)
            goto INSN_1815B7F0D
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (constant14 != 1)
            goto INSN_1815B7F0D
        endif

		if (constant18 == 0)
            goto INSN_1815B7DF1
        endif

		if (constant18 == 0)
            goto INSN_1815B7D8B
        endif
		ulong local23 = 0

		if (local23 >= local25)
            goto INSN_1815B7D07
        endif
		local23 += local23

		if (local23 == local25)
            goto INSN_1815B7D6F
        endif
		local23 += 1

		INSN_1815B7D07:
		  = local23.

		INSN_1815B7D6F:
		 += constant28
		 += 312
		 += constant23

		INSN_1815B7D8B:
		 += 20
		 += constant25
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815B7DF1:

		if (constant30 == 0)
            goto INSN_1815B7EB0
        endif
		ulong local37 = 0

		if (local37 >= local38)
            goto INSN_1815B7E38
        endif
		local37 += local37

		if (local37 == local38)
            goto INSN_1815B7E94
        endif
		local37 += 1

		INSN_1815B7E38:
		  = local37.

		INSN_1815B7E94:
		 += constant41
		 += 312
		 += constant36

		INSN_1815B7EB0:

		INSN_1815B7F0D:

		INSN_1815B7F16:
		local9 += 1
		return constant39

		INSN_1815B7FAC:
		return constant47



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.COMMANDREPLAY_LOAD_BANK_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr replay, System.Int32 commandindex, System.Guid bankguid, System.IntPtr bankfilename, FMOD.Studio.LOAD_BANK_FLAGS flags, System.IntPtr& bank, System.IntPtr userdata, System.AsyncCallback callback, System.Object object)
		ulong local10 = 0
		return local10



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.COMMANDREPLAY_LOAD_BANK_CALLBACK
	FMOD.RESULT EndInvoke(System.IntPtr& bank, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


