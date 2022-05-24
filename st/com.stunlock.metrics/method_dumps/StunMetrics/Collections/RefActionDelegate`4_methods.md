Type: RefActionDelegate`4


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`4
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`4
	System.Void Invoke(TObj& value, T1 param1, T2 param2, T3 param3)
		  = this.

		if ( != 0)
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_184E6B051
        endif
		System.Int64 local7 = 0xFFFF
		  = local6.
		  = local6.
		  = local6.

		if ( != local7)
            goto INSN_184E6ABDE
        endif
		throw new System.ExecutionEngineException()

		INSN_184E6ABDE:

		if (local8 == 0)
            goto INSN_184E6AC70
        endif
		  = .
		  = .

		if ( != 4)
            goto INSN_184E6AC31
        endif

		INSN_184E6AC31:

		INSN_184E6AC70:

		if ( == 0)
            goto INSN_184E6AFC2
        endif
		System.Int64 local9 = 0xFFFF

		if ( == local9)
            goto INSN_184E6AF70
        endif
		  = local9.

		if (value != 1)
            goto INSN_184E6AF70
        endif

		if ( == 0)
            goto INSN_184E6AF70
        endif

		if (local9 == 0)
            goto INSN_184E6AE17
        endif

		if (local9 == 0)
            goto INSN_184E6ADA6
        endif
		ulong local10 = 0

		if (local10 >= constant6)
            goto INSN_184E6AD17
        endif
		local10 += local10
		local10 += 1

		INSN_184E6AD17:
		  = local10.
		  = .
		  = .
		value += value
		value += 

		INSN_184E6ADA6:
		value += value
		  = .
		  = .

		INSN_184E6AE17:

		if (value == 0)
            goto INSN_184E6AEFA
        endif
		ulong local11 = 0

		if (local11 >= constant19)
            goto INSN_184E6AE69
        endif
		local11 += local11
		local11 += 1

		INSN_184E6AE69:
		  = .
		  = .
		  = .
		value += value
		value += value

		INSN_184E6AEFA:
		  = .
		  = .
		value += value
		  = .

		INSN_184E6AF70:
		  = .
		  = .

		INSN_184E6AFC2:
		  = .
		  = .
		local6 += 1

		INSN_184E6B051:
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`4
	System.IAsyncResult BeginInvoke(TObj& value, T1 param1, T2 param2, T3 param3, System.AsyncCallback callback, System.Object object)

		if (constant1 == 0)
		endif
        
		ulong local7 = 0
		return constant12



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`4
	System.Void EndInvoke(TObj& value, System.IAsyncResult result)
		return


