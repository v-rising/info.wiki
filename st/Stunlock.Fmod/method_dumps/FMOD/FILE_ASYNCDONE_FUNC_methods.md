Type: FILE_ASYNCDONE_FUNC


	Generated Pseudocode:

	Declaring Type: FMOD.FILE_ASYNCDONE_FUNC
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.FILE_ASYNCDONE_FUNC
	FMOD.RESULT Invoke(System.IntPtr info, FMOD.RESULT result)
		System.Delegate[] delegates = this.delegates
		ulong local4 = 0
		System.Int32 local5 = result.value__

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		endif
        

		if (1 == 0)
            goto INSN_1815D83CC
        endif

		if ( != 0xFFFF)
            goto INSN_1815D82BE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815D82BE:

		if (local8 == 0)
            goto INSN_1815D82E4
        endif

		if ( != 2)
            goto INSN_1815D8385
        endif

		INSN_1815D82E4:

		if ( == 0)
            goto INSN_1815D8385
        endif

		if ( == 0xFFFF)
            goto INSN_1815D8385
        endif

		if (info != 1)
            goto INSN_1815D8385
        endif

		if ( == 0)
            goto INSN_1815D8385
        endif

		if (0xFFFF == 0)
            goto INSN_1815D834A
        endif

		if (0xFFFF == 0)
            goto INSN_1815D8343
        endif

		INSN_1815D8343:

		INSN_1815D834A:

		if (0xFFFF == 0)
            goto INSN_1815D8372
        endif

		INSN_1815D8372:

		INSN_1815D8385:
		local4 += 1
		return 0xFFFF

		INSN_1815D83CC:
		return local4



	Generated Pseudocode:

	Declaring Type: FMOD.FILE_ASYNCDONE_FUNC
	System.IAsyncResult BeginInvoke(System.IntPtr info, FMOD.RESULT result, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: FMOD.FILE_ASYNCDONE_FUNC
	FMOD.RESULT EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


