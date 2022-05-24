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
            goto INSN_1841D3C94
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_1841D38CE
        endif
		throw new System.ExecutionEngineException()

		INSN_1841D38CE:

		if (local9 == 0)
            goto INSN_1841D393E
        endif

		if ( != 4)
            goto INSN_1841D391A
        endif

		INSN_1841D391A:

		INSN_1841D393E:

		if ( == 0)
            goto INSN_1841D3BCB
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_1841D3BC6
        endif
		  = local10.

		if (local8 != 1)
            goto INSN_1841D3BC6
        endif

		if ( == 0)
            goto INSN_1841D3BC6
        endif

		if (local10 == 0)
            goto INSN_1841D3AAD
        endif

		if (local10 == 0)
            goto INSN_1841D3A69
        endif
		ulong local11 = 0

		if (local11 >= param2)
            goto INSN_1841D39E7
        endif
		local11 += local11
		local11 += 1

		INSN_1841D39E7:
		  = local11.
		local11 += local11
		param2 += 

		INSN_1841D3A69:
		param2 += param2

		INSN_1841D3AAD:

		if (param2 == 0)
            goto INSN_1841D3B6C
        endif
		ulong local13 = 0

		if (local13 >= constant16)
            goto INSN_1841D3AF9
        endif
		local13 += local13

		if ( == param2)
            goto INSN_1841D3B4F
        endif
		local13 += 1

		INSN_1841D3AF9:
		  = .

		INSN_1841D3B4F:
		param2 += param2
		param2 += 

		INSN_1841D3B6C:
		 += param2
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1841D3BC6:

		if ( != 0)
            goto INSN_1841D3C03
        endif

		INSN_1841D3BCB:

		INSN_1841D3C03:
		local7 += 1
		  = .
		this. = constant19
		  = .
		this. = 
		this. = constant19

		INSN_1841D3C94:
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


