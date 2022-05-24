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
            goto INSN_1841D3034
        endif
		System.Int64 local8 = 0xFFFF
		  = local6.
		  = local6.
		  = local6.

		if ( != local8)
            goto INSN_1841D2D8E
        endif
		throw new System.ExecutionEngineException()

		INSN_1841D2D8E:

		if (local9 == 0)
            goto INSN_1841D2DBE
        endif

		if ( != 3)
            goto INSN_1841D2FCE
        endif

		INSN_1841D2DBE:

		if ( == 0)
            goto INSN_1841D2FB1
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_1841D2FAC
        endif
		  = local10.

		if (constant8 != 1)
            goto INSN_1841D2FAC
        endif

		if ( == 0)
            goto INSN_1841D2FAC
        endif

		if (local10 == 0)
            goto INSN_1841D2ECC
        endif

		if (local10 == 0)
            goto INSN_1841D2EB9
        endif
		ulong local11 = 0

		if (local11 >= param2)
            goto INSN_1841D2E57
        endif
		local11 += local11
		local11 += 1

		INSN_1841D2E57:
		  = local11.
		local11 += local11
		 += 312
		 += 

		INSN_1841D2EB9:
		 += 20
		 += constant17

		INSN_1841D2ECC:

		if (constant17 == 0)
            goto INSN_1841D2F6F
        endif
		ulong local13 = 0

		if (local13 >= constant16)
            goto INSN_1841D2F19
        endif
		local13 += local13

		if ( == constant17)
            goto INSN_1841D2F53
        endif
		local13 += 1

		INSN_1841D2F19:

		INSN_1841D2F53:
		param1 += param1
		 += 312
		 += 

		INSN_1841D2F6F:
		 += 312
		 += constant20
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1841D2FAC:

		if ( != 0)
            goto INSN_1841D2FC9
        endif

		INSN_1841D2FB1:

		INSN_1841D2FC9:

		INSN_1841D2FCE:
		local6 += 1
		this. = 

		INSN_1841D3034:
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


