Type: RefFuncDelegate`5


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`5
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`5
	TResult Invoke(TObj& value, T1 param1, T2 param2, T3 param3)
		  = .
		ulong local5 = 0
		this. = local5
		this. = local5
		this. = local5
		this. = local5
		this. = local5
		this. = local5
		this. = local5

		if ( != 0)
		     += 32
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_18514D5D4
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_18514D20E
        endif
		throw new System.ExecutionEngineException()

		INSN_18514D20E:

		if (local9 == 0)
            goto INSN_18514D27E
        endif

		if ( != 4)
            goto INSN_18514D25A
        endif

		INSN_18514D25A:

		INSN_18514D27E:

		if ( == 0)
            goto INSN_18514D50B
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_18514D506
        endif
		  = local10.

		if (local8 != 1)
            goto INSN_18514D506
        endif

		if ( == 0)
            goto INSN_18514D506
        endif

		if (local10 == 0)
            goto INSN_18514D3ED
        endif

		if (local10 == 0)
            goto INSN_18514D3A9
        endif
		ulong local11 = 0

		if (local11 >= param2)
            goto INSN_18514D327
        endif
		local11 += local11
		local11 += 1

		INSN_18514D327:
		  = local11.
		local11 += local11
		param2 += 

		INSN_18514D3A9:
		param2 += param2

		INSN_18514D3ED:

		if (param2 == 0)
            goto INSN_18514D4AC
        endif
		ulong local13 = 0

		if (local13 >= constant16)
            goto INSN_18514D439
        endif
		local13 += local13

		if ( == param2)
            goto INSN_18514D48F
        endif
		local13 += 1

		INSN_18514D439:
		  = .

		INSN_18514D48F:
		param2 += param2
		param2 += 

		INSN_18514D4AC:
		 += param2
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18514D506:

		if ( != 0)
            goto INSN_18514D543
        endif

		INSN_18514D50B:

		INSN_18514D543:
		local7 += 1
		  = .
		this. = constant19
		  = .
		this. = 
		this. = constant19

		INSN_18514D5D4:
		return this



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`5
	System.IAsyncResult BeginInvoke(TObj& value, T1 param1, T2 param2, T3 param3, System.AsyncCallback callback, System.Object object)
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`5
	TResult EndInvoke(TObj& value, System.IAsyncResult result)
		 = il2cppMethodInfo
		 = il2cppMethodInfo
		this. = 
		 = il2cppMethodInfo
		this. = 
		this. = 
		return this
		throw new System.NullReferenceException()


