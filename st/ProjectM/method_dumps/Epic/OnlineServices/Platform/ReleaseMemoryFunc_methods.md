Type: ReleaseMemoryFunc


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ReleaseMemoryFunc
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ReleaseMemoryFunc
	System.Void Invoke(System.IntPtr pointer)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_181972DEE
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_181972BCE
        endif
		throw new System.ExecutionEngineException()

		INSN_181972BCE:

		if (local8 == 0)
            goto INSN_181972BF1
        endif

		if ( != 1)
            goto INSN_181972DBE
        endif

		INSN_181972BF1:

		if ( == 0)
            goto INSN_181972DBE
        endif

		if ( == local7)
            goto INSN_181972DBE
        endif
		  = local8.

		if (pointer != 1)
            goto INSN_181972DBE
        endif

		if ( == 0)
            goto INSN_181972DBE
        endif

		if (local8 == 0)
            goto INSN_181972D09
        endif

		if (local8 == 0)
            goto INSN_181972CD7
        endif
		ulong local9 = 0

		if (local9 >= il2cppMethodInfo)
            goto INSN_181972C87
        endif
		local9 += local9

		if ( == null)
            goto INSN_181972CBB
        endif
		local9 += 1

		INSN_181972C87:
		  = local9.
		System.Int64 local10 = 0xFFFF

		INSN_181972CBB:
		pointer += pointer
		local10 += 312
		local10 += 

		INSN_181972CD7:
		local10 += 20
		local10 += local10
		System.Int64 local11 = 0xFFFF

		INSN_181972D09:

		if (local10 == 0)
            goto INSN_181972D97
        endif
		ulong local12 = 0

		if (local12 >= )
            goto INSN_181972D59
        endif
		local12 += local12
		local12 += 1

		INSN_181972D59:
		  = local10.
		System.Int64 local13 = 0xFFFF
		local11 += local11
		local13 += 312
		local13 += 

		INSN_181972D97:
		local13 += local13

		INSN_181972DBE:
		local5 += 1

		INSN_181972DEE:
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ReleaseMemoryFunc
	System.IAsyncResult BeginInvoke(System.IntPtr pointer, System.AsyncCallback callback, System.Object object)
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ReleaseMemoryFunc
	System.Void EndInvoke(System.IAsyncResult result)


