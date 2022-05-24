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
            goto INSN_182FD38CC
        endif
		System.Int64 local13 = 0xFFFF
		System.Delegate local14 = delegates[1]
		System.Delegate local15 = delegates[0]

		if (local14.method_info != local13)
            goto INSN_182FD352E
        endif
		throw new System.ExecutionEngineException()

		INSN_182FD352E:

		if (local16 == 0)
            goto INSN_182FD357F
        endif

		if ( != 7)
            goto INSN_182FD3836
        endif

		INSN_182FD357F:

		if (local15 == 0)
            goto INSN_182FD382D
        endif
		System.Int64 local21 = 0xFFFF

		if (local14.method_info == local21)
            goto INSN_182FD382D
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (constant14 != 1)
            goto INSN_182FD382D
        endif

		if (constant18 == 0)
            goto INSN_182FD3711
        endif

		if (constant18 == 0)
            goto INSN_182FD36AB
        endif
		ulong local23 = 0

		if (local23 >= local25)
            goto INSN_182FD3627
        endif
		local23 += local23

		if (local23 == local25)
            goto INSN_182FD368F
        endif
		local23 += 1

		INSN_182FD3627:
		  = local23.

		INSN_182FD368F:
		 += constant28
		 += 312
		 += constant23

		INSN_182FD36AB:
		 += 20
		 += constant25
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FD3711:

		if (constant30 == 0)
            goto INSN_182FD37D0
        endif
		ulong local37 = 0

		if (local37 >= local38)
            goto INSN_182FD3758
        endif
		local37 += local37

		if (local37 == local38)
            goto INSN_182FD37B4
        endif
		local37 += 1

		INSN_182FD3758:
		  = local37.

		INSN_182FD37B4:
		 += constant41
		 += 312
		 += constant36

		INSN_182FD37D0:

		INSN_182FD382D:

		INSN_182FD3836:
		local9 += 1
		return constant39

		INSN_182FD38CC:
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


