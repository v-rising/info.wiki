Type: RefActionDelegate`3


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`3
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`3
	System.Void Invoke(TObj& value, T1 param1, T2 param2)
		  = this.

		if ( != 0)
		     += 32
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_184E6A0A1
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_184E69E6E
        endif
		throw new System.ExecutionEngineException()

		INSN_184E69E6E:

		if (local8 == 0)
            goto INSN_184E69EA0
        endif

		if ( != 3)
            goto INSN_184E69E88
        endif

		INSN_184E69E88:

		INSN_184E69EA0:

		if ( == 0)
            goto INSN_184E6A065
        endif
		System.Int64 local9 = 0xFFFF

		if ( == local9)
            goto INSN_184E69E88
        endif
		  = local9.

		if (value != 1)
            goto INSN_184E69E88
        endif

		if ( == 0)
            goto INSN_184E69E88
        endif

		if (local9 == 0)
            goto INSN_184E69FA2
        endif

		if (local9 == 0)
            goto INSN_184E69F8F
        endif
		ulong local10 = 0

		if (local10 >= param1)
            goto INSN_184E69F37
        endif
		local10 += local10

		if ( == null)
            goto INSN_184E69F73
        endif
		local10 += 1

		INSN_184E69F37:
		  = local10.

		INSN_184E69F73:
		value += value
		 += 312
		 += 

		INSN_184E69F8F:
		 += 20
		 += constant12

		INSN_184E69FA2:

		if (constant12 == 0)
            goto INSN_184E6A032
        endif
		ulong local11 = 0

		if (local11 >= constant11)
            goto INSN_184E69FE9
        endif
		local11 += local11

		if ( == constant12)
            goto INSN_184E6A016
        endif
		local11 += 1

		INSN_184E69FE9:

		INSN_184E6A016:
		param1 += param1
		 += 312
		 += 

		INSN_184E6A032:
		 += 312
		 += constant14
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_184E6A065:
		local5 += 1

		INSN_184E6A0A1:
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`3
	System.IAsyncResult BeginInvoke(TObj& value, T1 param1, T2 param2, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`3
	System.Void EndInvoke(TObj& value, System.IAsyncResult result)
		return


