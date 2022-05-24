Type: MEMORY_REALLOC_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.MEMORY_REALLOC_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.MEMORY_REALLOC_CALLBACK
	System.IntPtr Invoke(System.IntPtr ptr, System.UInt32 size, FMOD.MEMORY_TYPE type, System.IntPtr sourcestr)
		System.Delegate[] delegates = this.delegates
		ulong local6 = 0
		System.UInt32 local7 = type.value__

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		endif
        

		if (1 == 0)
            goto INSN_1815CDD25
        endif

		if ( != 0xFFFF)
            goto INSN_1815CDBCE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815CDBCE:

		if (local11 == 0)
            goto INSN_1815CDBFC
        endif

		if ( != 4)
            goto INSN_1815CDCCB
        endif
		size = local7

		INSN_1815CDBFC:

		if ( == 0)
            goto INSN_1815CDCCB
        endif

		if ( == 0xFFFF)
            goto INSN_1815CDCCB
        endif

		if (ptr != 1)
            goto INSN_1815CDCCB
        endif

		if (constant13 == 0)
            goto INSN_1815CDC7C
        endif

		if (constant13 == 0)
            goto INSN_1815CDC75
        endif

		INSN_1815CDC75:

		INSN_1815CDC7C:

		if (constant13 == 0)
            goto INSN_1815CDCAE
        endif

		INSN_1815CDCAE:

		INSN_1815CDCCB:
		size = local7
		local6 += 1
		return constant13

		INSN_1815CDD25:
		return local6



	Generated Pseudocode:

	Declaring Type: FMOD.MEMORY_REALLOC_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr ptr, System.UInt32 size, FMOD.MEMORY_TYPE type, System.IntPtr sourcestr, System.AsyncCallback callback, System.Object object)
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: FMOD.MEMORY_REALLOC_CALLBACK
	System.IntPtr EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


