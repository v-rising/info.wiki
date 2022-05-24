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
            goto INSN_1841CF581
        endif
		System.Int64 local7 = 0xFFFF
		  = local6.
		  = local6.
		  = local6.

		if ( != local7)
            goto INSN_1841CF10E
        endif
		throw new System.ExecutionEngineException()

		INSN_1841CF10E:

		if (local8 == 0)
            goto INSN_1841CF1A0
        endif
		  = .
		  = .

		if ( != 4)
            goto INSN_1841CF161
        endif

		INSN_1841CF161:

		INSN_1841CF1A0:

		if ( == 0)
            goto INSN_1841CF4F2
        endif
		System.Int64 local9 = 0xFFFF

		if ( == local9)
            goto INSN_1841CF4A0
        endif
		  = local9.

		if (value != 1)
            goto INSN_1841CF4A0
        endif

		if ( == 0)
            goto INSN_1841CF4A0
        endif

		if (local9 == 0)
            goto INSN_1841CF347
        endif

		if (local9 == 0)
            goto INSN_1841CF2D6
        endif
		ulong local10 = 0

		if (local10 >= constant6)
            goto INSN_1841CF247
        endif
		local10 += local10
		local10 += 1

		INSN_1841CF247:
		  = local10.
		  = .
		  = .
		value += value
		value += 

		INSN_1841CF2D6:
		value += value
		  = .
		  = .

		INSN_1841CF347:

		if (value == 0)
            goto INSN_1841CF42A
        endif
		ulong local11 = 0

		if (local11 >= constant19)
            goto INSN_1841CF399
        endif
		local11 += local11
		local11 += 1

		INSN_1841CF399:
		  = .
		  = .
		  = .
		value += value
		value += value

		INSN_1841CF42A:
		  = .
		  = .
		value += value
		  = .

		INSN_1841CF4A0:
		  = .
		  = .

		INSN_1841CF4F2:
		  = .
		  = .
		local6 += 1

		INSN_1841CF581:
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`4
	System.IAsyncResult BeginInvoke(TObj& value, T1 param1, T2 param2, T3 param3, System.AsyncCallback callback, System.Object object)
		ulong local7 = 0
		return constant12



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`4
	System.Void EndInvoke(TObj& value, System.IAsyncResult result)
		return


