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
            goto INSN_1855E6BF6
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_1855E696E
        endif
		throw new System.ExecutionEngineException()

		INSN_1855E696E:

		if (local10 == 0)
            goto INSN_1855E69B3
        endif

		if ( != 3)
            goto INSN_1855E6997
        endif

		INSN_1855E6997:

		INSN_1855E69B3:

		if ( == 0)
            goto INSN_1855E6BB7
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_1855E6997
        endif
		  = local11.

		if (constant7 != 1)
            goto INSN_1855E6997
        endif

		if ( == 0)
            goto INSN_1855E6997
        endif

		if (local11 == 0)
            goto INSN_1855E6ADE
        endif

		if (local11 == 0)
            goto INSN_1855E6AA2
        endif
		ulong local12 = 0

		if (local12 >= interactionObject)
            goto INSN_1855E6A47
        endif
		local12 += local12

		if (constant15 == )
            goto INSN_1855E6A86
        endif
		local12 += 1

		INSN_1855E6A47:
		  = local12.

		INSN_1855E6A86:
		 += constant14
		local11 += 312
		local11 += 

		INSN_1855E6AA2:
		local12 += 20
		local12 += local12

		INSN_1855E6ADE:

		if (local11 == 0)
            goto INSN_1855E6B85
        endif
		ulong local13 = 0

		if (local13 >= constant19)
            goto INSN_1855E6B39
        endif
		local13 += local13

		if (constant22 == local11)
            goto INSN_1855E6B69
        endif
		local13 += 1

		INSN_1855E6B39:
		  = local11.

		INSN_1855E6B69:
		interactionObject += interactionObject
		 += 312
		 += 

		INSN_1855E6B85:
		 += 312
		 += constant18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1855E6BB7:
		local7 += 1

		INSN_1855E6BF6:
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem/InteractionEventDelegate
	System.IAsyncResult BeginInvoke(RootMotion.FinalIK.FullBodyBipedEffector effectorType, RootMotion.FinalIK.InteractionObject interactionObject, RootMotion.FinalIK.InteractionObject/InteractionEvent interactionEvent, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionSystem/InteractionEventDelegate
	System.Void EndInvoke(System.IAsyncResult result)


