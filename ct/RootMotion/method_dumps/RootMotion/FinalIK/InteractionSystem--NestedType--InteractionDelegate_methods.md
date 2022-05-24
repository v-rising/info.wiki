Type: InteractionDelegate


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem/InteractionDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem/InteractionDelegate
	System.Void Invoke(RootMotion.FinalIK.FullBodyBipedEffector effectorType, RootMotion.FinalIK.InteractionObject interactionObject)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_1813E055B
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_1813E030F
        endif
		throw new System.ExecutionEngineException()

		INSN_1813E030F:

		if (local9 == 0)
            goto INSN_1813E0346
        endif

		if ( != 2)
            goto INSN_1813E0332
        endif

		INSN_1813E0332:

		INSN_1813E0346:

		if ( == 0)
            goto INSN_1813E0522
        endif

		if ( == local8)
            goto INSN_1813E0332
        endif
		  = local9.

		if (constant7 != 1)
            goto INSN_1813E0332
        endif

		if ( == 0)
            goto INSN_1813E0332
        endif

		if (local9 == 0)
            goto INSN_1813E045F
        endif

		if (local9 == 0)
            goto INSN_1813E042B
        endif
		ulong local10 = 0

		if (local10 >= interactionObject)
            goto INSN_1813E03D7
        endif
		local10 += local10

		if ("{il2cpp array field il2cppMethodInfo->}" == )
            goto INSN_1813E040F
        endif
		local10 += 1

		INSN_1813E03D7:
		  = local10.

		INSN_1813E040F:
		 += constant14
		local9 += 

		INSN_1813E042B:
		local10 += 20
		local10 += local10

		INSN_1813E045F:

		if (local9 == 0)
            goto INSN_1813E04FB
        endif
		ulong local12 = 0

		if (local12 >= constant18)
            goto INSN_1813E04B9
        endif
		local12 += local12

		if (constant21 == local9)
            goto INSN_1813E04DF
        endif
		local12 += 1

		INSN_1813E04B9:
		  = local9.

		INSN_1813E04DF:
		interactionObject += interactionObject
		 += 312
		 += 

		INSN_1813E04FB:
		 += 312
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1813E0522:
		local6 += 1

		INSN_1813E055B:
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem/InteractionDelegate
	System.IAsyncResult BeginInvoke(RootMotion.FinalIK.FullBodyBipedEffector effectorType, RootMotion.FinalIK.InteractionObject interactionObject, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem/InteractionDelegate
	System.Void EndInvoke(System.IAsyncResult result)


