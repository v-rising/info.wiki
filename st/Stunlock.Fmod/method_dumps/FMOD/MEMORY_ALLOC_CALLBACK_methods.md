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
            goto INSN_1815C67D0
        endif

		if ( != 0xFFFF)
            goto INSN_1815C669E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815C669E:

		if (local9 == 0)
            goto INSN_1815C66C7
        endif

		if ( != 3)
            goto INSN_1815C6784
        endif

		INSN_1815C66C7:

		if ( == 0)
            goto INSN_1815C6784
        endif

		if ( == 0xFFFF)
            goto INSN_1815C6784
        endif

		if (size != 1)
            goto INSN_1815C6784
        endif

		if (constant12 == 0)
            goto INSN_1815C673F
        endif

		if (constant12 == 0)
            goto INSN_1815C6738
        endif

		INSN_1815C6738:

		INSN_1815C673F:

		if (constant12 == 0)
            goto INSN_1815C676C
        endif
		local6 = size

		INSN_1815C676C:

		INSN_1815C6784:
		size = local6
		local5 += 1
		return constant12

		INSN_1815C67D0:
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


