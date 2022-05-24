Type: LoopDone


	Generated Pseudocode:

	Declaring Type: LoopDone
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: LoopDone
	System.Boolean Invoke()
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local3 = 1
		endif
        
		ulong local4 = 0

		if (local3 == 0)
            goto INSN_181971DAF
        endif
		System.Int64 local5 = 0xFFFF
		System.Delegate local6 = delegates[1]
		System.Delegate local7 = delegates[0]

		if (local6.method_info != local5)
            goto INSN_181971C1E
        endif
		throw new System.ExecutionEngineException()

		INSN_181971C1E:

		if (local8 == 0)
            goto INSN_181971C3E
        endif

		if ( != 0)
            goto INSN_181971D7A
        endif

		INSN_181971C3E:

		if (local7 == 0)
            goto INSN_181971D7A
        endif

		if (local6.method_info == local5)
            goto INSN_181971D7A
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local6 != 1)
            goto INSN_181971D7A
        endif

		if ( == 0)
            goto INSN_181971D7A
        endif

		if (constant8 == 0)
            goto INSN_181971D34
        endif

		if (constant8 == 0)
            goto INSN_181971D21
        endif
		ulong local10 = 0

		if (local10 >= local12)
            goto INSN_181971CD7
        endif
		local10 += local10

		if (local10 == local12)
            goto INSN_181971D05
        endif
		local10 += 1

		INSN_181971CD7:
		  = local10.
		System.Int64 local13 = 0xFFFF

		INSN_181971D05:
		local10 += local10
		local13 += 312
		local13 += constant13

		INSN_181971D21:
		local13 += 20
		local13 += local13
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181971D34:

		if (constant16 == 0)
            goto INSN_181971D55
        endif
		System.Int64 local14 = 0xFFFF

		INSN_181971D55:
		local14 += 312
		 += local14
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181971D7A:
		local4 += 1
		return constant16

		INSN_181971DAF:
		ulong local16 = 0
		return local16



	Generated Pseudocode:

	Declaring Type: LoopDone
	System.IAsyncResult BeginInvoke(System.AsyncCallback callback, System.Object object)
		return 



	Generated Pseudocode:

	Declaring Type: LoopDone
	System.Boolean EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


