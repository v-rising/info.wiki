Type: MEMORY_ALLOC_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.MEMORY_ALLOC_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.MEMORY_ALLOC_CALLBACK
	System.IntPtr Invoke(System.UInt32 size, FMOD.MEMORY_TYPE type, System.IntPtr sourcestr)
		System.Delegate[] delegates = this.delegates
		ulong local5 = 0
		System.UInt32 local6 = type.value__

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		endif
        

		if (1 == 0)
            goto INSN_182FE20C0
        endif

		if ( != 0xFFFF)
            goto INSN_182FE1F8E
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE1F8E:

		if (local9 == 0)
            goto INSN_182FE1FB7
        endif

		if ( != 3)
            goto INSN_182FE2074
        endif

		INSN_182FE1FB7:

		if ( == 0)
            goto INSN_182FE2074
        endif

		if ( == 0xFFFF)
            goto INSN_182FE2074
        endif

		if (size != 1)
            goto INSN_182FE2074
        endif

		if (constant12 == 0)
            goto INSN_182FE202F
        endif

		if (constant12 == 0)
            goto INSN_182FE2028
        endif

		INSN_182FE2028:

		INSN_182FE202F:

		if (constant12 == 0)
            goto INSN_182FE205C
        endif
		local6 = size

		INSN_182FE205C:

		INSN_182FE2074:
		size = local6
		local5 += 1
		return constant12

		INSN_182FE20C0:
		return local5



	Generated Pseudocode:

	Declaring Type: FMOD.MEMORY_ALLOC_CALLBACK
	System.IAsyncResult BeginInvoke(System.UInt32 size, FMOD.MEMORY_TYPE type, System.IntPtr sourcestr, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: FMOD.MEMORY_ALLOC_CALLBACK
	System.IntPtr EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


