Type: RefFuncDelegate`4


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`4
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`4
	TResult Invoke(TObj& value, T1 param1, T2 param2)
		ulong local4 = 0
		this. = local4
		this. = local4
		this. = local4
		  = .

		if (local4 != 0)
		      = local4.
		    System.Int32 32 = 32
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_18514C694
        endif
		System.Int64 local8 = 0xFFFF
		  = local6.
		  = local6.
		  = local6.

		if ( != local8)
            goto INSN_18514C3EE
        endif
		throw new System.ExecutionEngineException()

		INSN_18514C3EE:

		if (local9 == 0)
            goto INSN_18514C41E
        endif

		if ( != 3)
            goto INSN_18514C62E
        endif

		INSN_18514C41E:

		if ( == 0)
            goto INSN_18514C611
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_18514C60C
        endif
		  = local10.

		if (constant8 != 1)
            goto INSN_18514C60C
        endif

		if ( == 0)
            goto INSN_18514C60C
        endif

		if (local10 == 0)
            goto INSN_18514C52C
        endif

		if (local10 == 0)
            goto INSN_18514C519
        endif
		ulong local11 = 0

		if (local11 >= param2)
            goto INSN_18514C4B7
        endif
		local11 += local11
		local11 += 1

		INSN_18514C4B7:
		  = local11.
		local11 += local11
		 += 312
		 += 

		INSN_18514C519:
		 += 20
		 += constant17

		INSN_18514C52C:

		if (constant17 == 0)
            goto INSN_18514C5CF
        endif
		ulong local13 = 0

		if (local13 >= constant16)
            goto INSN_18514C579
        endif
		local13 += local13

		if ( == constant17)
            goto INSN_18514C5B3
        endif
		local13 += 1

		INSN_18514C579:

		INSN_18514C5B3:
		param1 += param1
		 += 312
		 += 

		INSN_18514C5CF:
		 += 312
		 += constant20
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18514C60C:

		if ( != 0)
            goto INSN_18514C629
        endif

		INSN_18514C611:

		INSN_18514C629:

		INSN_18514C62E:
		local6 += 1
		this. = 

		INSN_18514C694:
		return this



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`4
	System.IAsyncResult BeginInvoke(TObj& value, T1 param1, T2 param2, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`4
	TResult EndInvoke(TObj& value, System.IAsyncResult result)
		 = il2cppMethodInfo
		this. = 
		return this
		throw new System.NullReferenceException()


