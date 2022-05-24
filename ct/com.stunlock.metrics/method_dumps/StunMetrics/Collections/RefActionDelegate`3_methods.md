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
            goto INSN_1841CE5D1
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_1841CE39E
        endif
		throw new System.ExecutionEngineException()

		INSN_1841CE39E:

		if (local8 == 0)
            goto INSN_1841CE3D0
        endif

		if ( != 3)
            goto INSN_1841CE3B8
        endif

		INSN_1841CE3B8:

		INSN_1841CE3D0:

		if ( == 0)
            goto INSN_1841CE595
        endif
		System.Int64 local9 = 0xFFFF

		if ( == local9)
            goto INSN_1841CE3B8
        endif
		  = local9.

		if (value != 1)
            goto INSN_1841CE3B8
        endif

		if ( == 0)
            goto INSN_1841CE3B8
        endif

		if (local9 == 0)
            goto INSN_1841CE4D2
        endif

		if (local9 == 0)
            goto INSN_1841CE4BF
        endif
		ulong local10 = 0

		if (local10 >= param1)
            goto INSN_1841CE467
        endif
		local10 += local10

		if ( == null)
            goto INSN_1841CE4A3
        endif
		local10 += 1

		INSN_1841CE467:
		  = local10.

		INSN_1841CE4A3:
		value += value
		 += 312
		 += 

		INSN_1841CE4BF:
		 += 20
		 += constant12

		INSN_1841CE4D2:

		if (constant12 == 0)
            goto INSN_1841CE562
        endif
		ulong local11 = 0

		if (local11 >= constant11)
            goto INSN_1841CE519
        endif
		local11 += local11

		if ( == constant12)
            goto INSN_1841CE546
        endif
		local11 += 1

		INSN_1841CE519:

		INSN_1841CE546:
		param1 += param1
		 += 312
		 += 

		INSN_1841CE562:
		 += 312
		 += constant14
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1841CE595:
		local5 += 1

		INSN_1841CE5D1:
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


