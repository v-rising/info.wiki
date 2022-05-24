Type: RefFuncDelegate`3


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`3
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`3
	TResult Invoke(TObj& value, T1 param1)
		  = this.
		ulong local3 = 0

		if ( != 0)
		else
		    System.Int64 local4 = 1
		endif
        

		if (local4 == 0)
            goto INSN_18514B910
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_18514B6DE
        endif
		throw new System.ExecutionEngineException()

		INSN_18514B6DE:

		if (local7 == 0)
            goto INSN_18514B707
        endif

		if ( == 2)
            goto INSN_18514B8D2
        endif

		INSN_18514B707:

		if ( == 0)
            goto INSN_18514B8D2
        endif
		System.Int64 local8 = 0xFFFF

		if ( == local8)
            goto INSN_18514B6F4
        endif
		  = local8.

		if (constant2 != 1)
            goto INSN_18514B6F4
        endif

		if ( == 0)
            goto INSN_18514B6F4
        endif

		if (local8 == 0)
            goto INSN_18514B81F
        endif

		if (local8 == 0)
            goto INSN_18514B7EA
        endif
		ulong local9 = 0

		if (local9 >= param1)
            goto INSN_18514B797
        endif
		local9 += local9

		if ("{il2cpp array field il2cppMethodInfo->}" == )
            goto INSN_18514B7CE
        endif
		local9 += 1

		INSN_18514B797:
		  = local9.

		INSN_18514B7CE:
		value += value
		 += 312
		 += 

		INSN_18514B7EA:
		 += 20
		 += constant13

		INSN_18514B81F:

		if (constant13 == 0)
            goto INSN_18514B8A8
        endif
		ulong local10 = 0

		if (local10 >= constant13)
            goto INSN_18514B867
        endif
		local10 += local10

		if ( == constant13)
            goto INSN_18514B88C
        endif
		local10 += 1

		INSN_18514B867:
		  = local10.

		INSN_18514B88C:
		value += value
		 += 312
		 += 

		INSN_18514B8A8:
		 += constant16

		INSN_18514B8D2:
		local3 += 1
		System.Int64 local11 = 0xFFFF
		return constant16

		INSN_18514B910:
		return local11



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`3
	System.IAsyncResult BeginInvoke(TObj& value, T1 param1, System.AsyncCallback callback, System.Object object)
		return constant1



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`3
	TResult EndInvoke(TObj& value, System.IAsyncResult result)
		return 


