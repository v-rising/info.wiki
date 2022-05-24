Type: MEMORY_FREE_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.MEMORY_FREE_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.MEMORY_FREE_CALLBACK
	System.Void Invoke(System.IntPtr ptr, FMOD.MEMORY_TYPE type, System.IntPtr sourcestr)
		System.Delegate[] delegates = this.delegates
		System.UInt32 local5 = type.value__

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        
		ulong local8 = 0

		if (local7 == 0)
            goto INSN_182FE4752
        endif
		System.Int64 local10 = 0xFFFF

		if ( != local10)
            goto INSN_182FE462E
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE462E:

		if (local11 == 0)
            goto INSN_182FE4657
        endif

		if ( != 3)
            goto INSN_182FE4714
        endif

		INSN_182FE4657:

		if ( == 0)
            goto INSN_182FE4714
        endif
		System.Int64 local12 = 0xFFFF

		if ( == local12)
            goto INSN_182FE4714
        endif
		  = local12.

		if (ptr != 1)
            goto INSN_182FE4714
        endif

		if (constant9 == 0)
            goto INSN_182FE46CF
        endif
		sourcestr = ptr

		if (constant9 == 0)
            goto INSN_182FE46C8
        endif

		INSN_182FE46C8:

		INSN_182FE46CF:

		if (constant9 == 0)
            goto INSN_182FE46FC
        endif

		INSN_182FE46FC:
		sourcestr = ptr

		INSN_182FE4714:
		local8 += 1

		INSN_182FE4752:
		return



	Generated Pseudocode:

	Declaring Type: FMOD.MEMORY_FREE_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr ptr, FMOD.MEMORY_TYPE type, System.IntPtr sourcestr, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: FMOD.MEMORY_FREE_CALLBACK
	System.Void EndInvoke(System.IAsyncResult result)


