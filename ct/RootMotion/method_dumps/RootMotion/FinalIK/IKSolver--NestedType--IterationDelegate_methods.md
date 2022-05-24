Type: IterationDelegate


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/IterationDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/IterationDelegate
	System.Void Invoke(System.Int32 i)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_18138976E
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_18138954E
        endif
		throw new System.ExecutionEngineException()

		INSN_18138954E:

		if (local8 == 0)
            goto INSN_181389571
        endif

		if ( != 1)
            goto INSN_18138973E
        endif

		INSN_181389571:

		if ( == 0)
            goto INSN_18138973E
        endif

		if ( == local7)
            goto INSN_18138973E
        endif
		  = local8.

		if (i != 1)
            goto INSN_18138973E
        endif

		if ( == 0)
            goto INSN_18138973E
        endif

		if (local8 == 0)
            goto INSN_181389689
        endif

		if (local8 == 0)
            goto INSN_181389657
        endif
		ulong local9 = 0

		if (local9 >= il2cppMethodInfo)
            goto INSN_181389607
        endif
		local9 += local9

		if ( == null)
            goto INSN_18138963B
        endif
		local9 += 1

		INSN_181389607:
		  = local9.
		System.Int64 local10 = 0xFFFF

		INSN_18138963B:
		i += i
		local10 += 312
		local10 += 

		INSN_181389657:
		local10 += 20
		local10 += local10
		System.Int64 local11 = 0xFFFF

		INSN_181389689:

		if (local10 == 0)
            goto INSN_181389717
        endif
		ulong local12 = 0

		if (local12 >= )
            goto INSN_1813896D9
        endif
		local12 += local12
		local12 += 1

		INSN_1813896D9:
		  = local10.
		System.Int64 local13 = 0xFFFF
		local11 += local11
		local13 += 312
		local13 += 

		INSN_181389717:
		local13 += local13

		INSN_18138973E:
		local5 += 1

		INSN_18138976E:
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/IterationDelegate
	System.IAsyncResult BeginInvoke(System.Int32 i, System.AsyncCallback callback, System.Object object)
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/IterationDelegate
	System.Void EndInvoke(System.IAsyncResult result)


