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
            goto INSN_1804C2ABF
        endif
		System.Int64 local5 = 0xFFFF

		if ( != local5)
            goto INSN_1804C289F
        endif
		throw new System.ExecutionEngineException()

		INSN_1804C289F:

		if (local6 == 0)
            goto INSN_1804C28C9
        endif

		if ( != 1)
            goto INSN_1804C28B9
        endif

		INSN_1804C28B9:

		INSN_1804C28C9:

		if ( == 0)
            goto INSN_1804C2A91
        endif

		if ( == local5)
            goto INSN_1804C28B9
        endif
		  = local6.

		if (value != 1)
            goto INSN_1804C28B9
        endif

		if ( == 0)
            goto INSN_1804C28B9
        endif

		if (local6 == 0)
            goto INSN_1804C29DD
        endif

		if (local6 == 0)
            goto INSN_1804C29A9
        endif
		ulong local7 = 0

		if (local7 >= il2cppMethodInfo)
            goto INSN_1804C2957
        endif
		local7 += local7

		if ( == null)
            goto INSN_1804C298C
        endif
		local7 += 1

		INSN_1804C2957:
		  = local7.
		System.Int64 local8 = 0xFFFF

		INSN_1804C298C:
		value += value
		local8 += 312
		local8 += 

		INSN_1804C29A9:
		local8 += 20
		local8 += local8
		System.Int64 local9 = 0xFFFF

		INSN_1804C29DD:

		if (local8 == 0)
            goto INSN_1804C2A69
        endif
		ulong local10 = 0

		if (local10 >= )
            goto INSN_1804C2A29
        endif
		local10 += local10
		local10 += 1

		INSN_1804C2A29:
		  = local8.
		System.Int64 local11 = 0xFFFF
		local9 += local9
		local11 += 312
		local11 += 

		INSN_1804C2A69:
		local11 += local11

		INSN_1804C2A91:
		local3 += 1

		INSN_1804C2ABF:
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


