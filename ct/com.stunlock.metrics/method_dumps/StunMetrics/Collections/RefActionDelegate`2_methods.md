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
            goto INSN_1837D7847
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_1837D761E
        endif
		throw new System.ExecutionEngineException()

		INSN_1837D761E:

		if (local7 == 0)
            goto INSN_1837D764B
        endif

		if ( != 2)
            goto INSN_1837D7638
        endif

		INSN_1837D7638:

		INSN_1837D764B:

		if ( == 0)
            goto INSN_1837D7817
        endif
		System.Int64 local8 = 0xFFFF

		if ( == local8)
            goto INSN_1837D7638
        endif
		  = local8.

		if (value != 1)
            goto INSN_1837D7638
        endif

		if ( == 0)
            goto INSN_1837D7638
        endif

		if (local8 == 0)
            goto INSN_1837D7761
        endif

		if (local8 == 0)
            goto INSN_1837D772B
        endif
		ulong local9 = 0

		if (local9 >= param1)
            goto INSN_1837D76D7
        endif
		local9 += local9

		if ("{il2cpp array field il2cppMethodInfo->}" == )
            goto INSN_1837D770E
        endif
		local9 += 1

		INSN_1837D76D7:
		  = local9.

		INSN_1837D770E:
		value += value
		 += 312
		 += 

		INSN_1837D772B:
		 += 20
		 += constant13

		INSN_1837D7761:

		if (constant13 == 0)
            goto INSN_1837D77EB
        endif
		ulong local10 = 0

		if (local10 >= constant12)
            goto INSN_1837D77A9
        endif
		local10 += local10
		local10 += 1

		INSN_1837D77A9:
		param1 += param1
		 += 312
		 += 

		INSN_1837D77EB:
		 += 312
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1837D7817:
		local4 += 1

		INSN_1837D7847:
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


