Type: InteractionEventDelegate


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem/InteractionEventDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem/InteractionEventDelegate
	System.Void Invoke(RootMotion.FinalIK.FullBodyBipedEffector effectorType, RootMotion.FinalIK.InteractionObject interactionObject, RootMotion.FinalIK.InteractionObject/InteractionEvent interactionEvent)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_183CFB7E6
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_183CFB55E
        endif
		throw new System.ExecutionEngineException()

		INSN_183CFB55E:

		if (local10 == 0)
            goto INSN_183CFB5A3
        endif

		if ( != 3)
            goto INSN_183CFB587
        endif

		INSN_183CFB587:

		INSN_183CFB5A3:

		if ( == 0)
            goto INSN_183CFB7A7
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_183CFB587
        endif
		  = local11.

		if (constant7 != 1)
            goto INSN_183CFB587
        endif

		if ( == 0)
            goto INSN_183CFB587
        endif

		if (local11 == 0)
            goto INSN_183CFB6CE
        endif

		if (local11 == 0)
            goto INSN_183CFB692
        endif
		ulong local12 = 0

		if (local12 >= interactionObject)
            goto INSN_183CFB637
        endif
		local12 += local12

		if (constant15 == )
            goto INSN_183CFB676
        endif
		local12 += 1

		INSN_183CFB637:
		  = local12.

		INSN_183CFB676:
		 += constant14
		local11 += 312
		local11 += 

		INSN_183CFB692:
		local12 += 20
		local12 += local12

		INSN_183CFB6CE:

		if (local11 == 0)
            goto INSN_183CFB775
        endif
		ulong local13 = 0

		if (local13 >= constant19)
            goto INSN_183CFB729
        endif
		local13 += local13

		if (constant22 == local11)
            goto INSN_183CFB759
        endif
		local13 += 1

		INSN_183CFB729:
		  = local11.

		INSN_183CFB759:
		interactionObject += interactionObject
		 += 312
		 += 

		INSN_183CFB775:
		 += 312
		 += constant18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183CFB7A7:
		local7 += 1

		INSN_183CFB7E6:
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem/InteractionEventDelegate
	System.IAsyncResult BeginInvoke(RootMotion.FinalIK.FullBodyBipedEffector effectorType, RootMotion.FinalIK.InteractionObject interactionObject, RootMotion.FinalIK.InteractionObject/InteractionEvent interactionEvent, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem/InteractionEventDelegate
	System.Void EndInvoke(System.IAsyncResult result)


