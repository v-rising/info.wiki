Type: RefActionDelegate`2


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`2
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`2
	System.Void Invoke(TObj& value, T1 param1)
		  = this.

		if ( != 0)
		     += 32
		else
		    System.Int64 local3 = 1
		endif
        
		ulong local4 = 0

		if (local3 == 0)
            goto INSN_184DDC3E7
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_184DDC1BE
        endif
		throw new System.ExecutionEngineException()

		INSN_184DDC1BE:

		if (local7 == 0)
            goto INSN_184DDC1EB
        endif

		if ( != 2)
            goto INSN_184DDC1D8
        endif

		INSN_184DDC1D8:

		INSN_184DDC1EB:

		if ( == 0)
            goto INSN_184DDC3B7
        endif
		System.Int64 local8 = 0xFFFF

		if ( == local8)
            goto INSN_184DDC1D8
        endif
		  = local8.

		if (value != 1)
            goto INSN_184DDC1D8
        endif

		if ( == 0)
            goto INSN_184DDC1D8
        endif

		if (local8 == 0)
            goto INSN_184DDC301
        endif

		if (local8 == 0)
            goto INSN_184DDC2CB
        endif
		ulong local9 = 0

		if (local9 >= param1)
            goto INSN_184DDC277
        endif
		local9 += local9

		if ("{il2cpp array field il2cppMethodInfo->}" == )
            goto INSN_184DDC2AE
        endif
		local9 += 1

		INSN_184DDC277:
		  = local9.

		INSN_184DDC2AE:
		value += value
		 += 312
		 += 

		INSN_184DDC2CB:
		 += 20
		 += constant13

		INSN_184DDC301:

		if (constant13 == 0)
            goto INSN_184DDC38B
        endif
		ulong local10 = 0

		if (local10 >= constant12)
            goto INSN_184DDC349
        endif
		local10 += local10
		local10 += 1

		INSN_184DDC349:
		param1 += param1
		 += 312
		 += 

		INSN_184DDC38B:
		 += 312
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_184DDC3B7:
		local4 += 1

		INSN_184DDC3E7:
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`2
	System.IAsyncResult BeginInvoke(TObj& value, T1 param1, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefActionDelegate`2
	System.Void EndInvoke(TObj& value, System.IAsyncResult result)
		return


