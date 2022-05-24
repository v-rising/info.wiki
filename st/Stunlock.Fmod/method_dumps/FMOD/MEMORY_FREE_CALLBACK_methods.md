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
            goto INSN_1815C8E62
        endif
		System.Int64 local10 = 0xFFFF

		if ( != local10)
            goto INSN_1815C8D3E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815C8D3E:

		if (local11 == 0)
            goto INSN_1815C8D67
        endif

		if ( != 3)
            goto INSN_1815C8E24
        endif

		INSN_1815C8D67:

		if ( == 0)
            goto INSN_1815C8E24
        endif
		System.Int64 local12 = 0xFFFF

		if ( == local12)
            goto INSN_1815C8E24
        endif
		  = local12.

		if (ptr != 1)
            goto INSN_1815C8E24
        endif

		if (constant9 == 0)
            goto INSN_1815C8DDF
        endif
		sourcestr = ptr

		if (constant9 == 0)
            goto INSN_1815C8DD8
        endif

		INSN_1815C8DD8:

		INSN_1815C8DDF:

		if (constant9 == 0)
            goto INSN_1815C8E0C
        endif

		INSN_1815C8E0C:
		sourcestr = ptr

		INSN_1815C8E24:
		local8 += 1

		INSN_1815C8E62:
		return



	Generated Pseudocode:

	Declaring Type: FMOD.MEMORY_FREE_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr ptr, FMOD.MEMORY_TYPE type, System.IntPtr sourcestr, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: FMOD.MEMORY_FREE_CALLBACK
	System.Void EndInvoke(System.IAsyncResult result)


