Type: RefActionDelegate`1


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`1
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`1
	System.Void Invoke(TObj& value)
		  = this.

		if ( != 0)
		     += 32
		else
		    System.Int64 local2 = 1
		endif
        
		ulong local3 = 0

		if (local2 == 0)
            goto INSN_1817F99EF
        endif
		System.Int64 local5 = 0xFFFF

		if ( != local5)
            goto INSN_1817F97CF
        endif
		throw new System.ExecutionEngineException()

		INSN_1817F97CF:

		if (local6 == 0)
            goto INSN_1817F97F9
        endif

		if ( != 1)
            goto INSN_1817F97E9
        endif

		INSN_1817F97E9:

		INSN_1817F97F9:

		if ( == 0)
            goto INSN_1817F99C1
        endif

		if ( == local5)
            goto INSN_1817F97E9
        endif
		  = local6.

		if (value != 1)
            goto INSN_1817F97E9
        endif

		if ( == 0)
            goto INSN_1817F97E9
        endif

		if (local6 == 0)
            goto INSN_1817F990D
        endif

		if (local6 == 0)
            goto INSN_1817F98D9
        endif
		ulong local7 = 0

		if (local7 >= il2cppMethodInfo)
            goto INSN_1817F9887
        endif
		local7 += local7

		if ( == null)
            goto INSN_1817F98BC
        endif
		local7 += 1

		INSN_1817F9887:
		  = local7.
		System.Int64 local8 = 0xFFFF

		INSN_1817F98BC:
		value += value
		local8 += 312
		local8 += 

		INSN_1817F98D9:
		local8 += 20
		local8 += local8
		System.Int64 local9 = 0xFFFF

		INSN_1817F990D:

		if (local8 == 0)
            goto INSN_1817F9999
        endif
		ulong local10 = 0

		if (local10 >= )
            goto INSN_1817F9959
        endif
		local10 += local10
		local10 += 1

		INSN_1817F9959:
		  = local8.
		System.Int64 local11 = 0xFFFF
		local9 += local9
		local11 += 312
		local11 += 

		INSN_1817F9999:
		local11 += local11

		INSN_1817F99C1:
		local3 += 1

		INSN_1817F99EF:
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`1
	System.IAsyncResult BeginInvoke(TObj& value, System.AsyncCallback callback, System.Object object)
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`1
	System.Void EndInvoke(TObj& value, System.IAsyncResult result)
		return


