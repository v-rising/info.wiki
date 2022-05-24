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
            goto INSN_18451785B
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_18451760F
        endif
		throw new System.ExecutionEngineException()

		INSN_18451760F:

		if (local9 == 0)
            goto INSN_184517646
        endif

		if ( != 2)
            goto INSN_184517632
        endif

		INSN_184517632:

		INSN_184517646:

		if ( == 0)
            goto INSN_184517822
        endif

		if ( == local8)
            goto INSN_184517632
        endif
		  = local9.

		if (constant7 != 1)
            goto INSN_184517632
        endif

		if ( == 0)
            goto INSN_184517632
        endif

		if (local9 == 0)
            goto INSN_18451775F
        endif

		if (local9 == 0)
            goto INSN_18451772B
        endif
		ulong local10 = 0

		if (local10 >= interactionObject)
            goto INSN_1845176D7
        endif
		local10 += local10

		if ("{il2cpp array field il2cppMethodInfo->}" == )
            goto INSN_18451770F
        endif
		local10 += 1

		INSN_1845176D7:
		  = local10.

		INSN_18451770F:
		 += constant14
		local9 += 

		INSN_18451772B:
		local10 += 20
		local10 += local10

		INSN_18451775F:

		if (local9 == 0)
            goto INSN_1845177FB
        endif
		ulong local12 = 0

		if (local12 >= constant18)
            goto INSN_1845177B9
        endif
		local12 += local12

		if (constant21 == local9)
            goto INSN_1845177DF
        endif
		local12 += 1

		INSN_1845177B9:
		  = local9.

		INSN_1845177DF:
		interactionObject += interactionObject
		 += 312
		 += 

		INSN_1845177FB:
		 += 312
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_184517822:
		local6 += 1

		INSN_18451785B:
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem/InteractionDelegate
	System.IAsyncResult BeginInvoke(RootMotion.FinalIK.FullBodyBipedEffector effectorType, RootMotion.FinalIK.InteractionObject interactionObject, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem/InteractionDelegate
	System.Void EndInvoke(System.IAsyncResult result)


