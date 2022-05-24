Type: RefFuncDelegate`2


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`2
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`2
	TResult Invoke(TObj& value)
		  = this.
		ulong local2 = 0

		if ( != 0)
		else
		    System.Int64 local3 = 1
		endif
        

		if (local3 == 0)
            goto INSN_1827AC838
        endif
		System.Int64 local5 = 0xFFFF

		if ( != local5)
            goto INSN_1827AC60E
        endif
		throw new System.ExecutionEngineException()

		INSN_1827AC60E:

		if (local6 == 0)
            goto INSN_1827AC638
        endif

		if ( != 1)
            goto INSN_1827AC628
        endif

		INSN_1827AC628:

		INSN_1827AC638:

		if ( == 0)
            goto INSN_1827AC7FD
        endif

		if ( == local5)
            goto INSN_1827AC628
        endif
		  = local6.

		if (value != 1)
            goto INSN_1827AC628
        endif

		if ( == 0)
            goto INSN_1827AC628
        endif

		if (local6 == 0)
            goto INSN_1827AC749
        endif

		if (local6 == 0)
            goto INSN_1827AC717
        endif
		ulong local7 = 0

		if (local7 >= il2cppMethodInfo)
            goto INSN_1827AC6C7
        endif
		local7 += local7

		if ( == null)
            goto INSN_1827AC6FB
        endif
		local7 += 1

		INSN_1827AC6C7:
		  = local7.
		System.Int64 local8 = 0xFFFF

		INSN_1827AC6FB:
		value += value
		local8 += 312
		local8 += 

		INSN_1827AC717:
		local8 += 20
		local8 += local8

		INSN_1827AC749:

		if (local8 == 0)
            goto INSN_1827AC7D5
        endif
		ulong local10 = 0

		if (local10 >= constant12)
            goto INSN_1827AC797
        endif
		local10 += local10

		if (constant14 == local8)
            goto INSN_1827AC7B9
        endif
		local10 += 1

		INSN_1827AC797:
		  = local10.
		System.Int64 local11 = 0xFFFF

		INSN_1827AC7B9:
		value += value
		local11 += 312
		local11 += 

		INSN_1827AC7D5:
		local11 += 312
		 += local11
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1827AC7FD:
		local2 += 1
		return local11

		INSN_1827AC838:
		return value



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`2
	System.IAsyncResult BeginInvoke(TObj& value, System.AsyncCallback callback, System.Object object)
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`2
	TResult EndInvoke(TObj& value, System.IAsyncResult result)
		return 


