Type: FILE_ASYNCCANCEL_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.FILE_ASYNCCANCEL_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.FILE_ASYNCCANCEL_CALLBACK
	FMOD.RESULT Invoke(System.IntPtr info, System.IntPtr userdata)
		System.Delegate[] delegates = this.delegates
		ulong local4 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		endif
        

		if (1 == 0)
            goto INSN_1815D817C
        endif

		if ( != 0xFFFF)
            goto INSN_1815D806E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815D806E:

		if (local7 == 0)
            goto INSN_1815D8094
        endif

		if ( != 2)
            goto INSN_1815D8135
        endif

		INSN_1815D8094:

		if ( == 0)
            goto INSN_1815D8135
        endif

		if ( == 0xFFFF)
            goto INSN_1815D8135
        endif

		if (info != 1)
            goto INSN_1815D8135
        endif

		if ( == 0)
            goto INSN_1815D8135
        endif

		if (0xFFFF == 0)
            goto INSN_1815D80FA
        endif
		userdata = info

		if (0xFFFF == 0)
            goto INSN_1815D80F3
        endif

		INSN_1815D80F3:

		INSN_1815D80FA:

		if (0xFFFF == 0)
            goto INSN_1815D8122
        endif
		userdata = info

		INSN_1815D8122:
		userdata = info

		INSN_1815D8135:
		local4 += 1
		return 0xFFFF

		INSN_1815D817C:
		return local4



	Generated Pseudocode:

	Declaring Type: FMOD.FILE_ASYNCCANCEL_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr info, System.IntPtr userdata, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: FMOD.FILE_ASYNCCANCEL_CALLBACK
	FMOD.RESULT EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


