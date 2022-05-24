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
            goto INSN_182FE9615
        endif

		if ( != 0xFFFF)
            goto INSN_182FE94BE
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE94BE:

		if (local11 == 0)
            goto INSN_182FE94EC
        endif

		if ( != 4)
            goto INSN_182FE95BB
        endif
		size = local7

		INSN_182FE94EC:

		if ( == 0)
            goto INSN_182FE95BB
        endif

		if ( == 0xFFFF)
            goto INSN_182FE95BB
        endif

		if (ptr != 1)
            goto INSN_182FE95BB
        endif

		if (constant13 == 0)
            goto INSN_182FE956C
        endif

		if (constant13 == 0)
            goto INSN_182FE9565
        endif

		INSN_182FE9565:

		INSN_182FE956C:

		if (constant13 == 0)
            goto INSN_182FE959E
        endif

		INSN_182FE959E:

		INSN_182FE95BB:
		size = local7
		local6 += 1
		return constant13

		INSN_182FE9615:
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


