Type: EncodingFinishedFunc


	Generated Pseudocode:

	Declaring Type: ProjectM.EncodingFinishedFunc
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.EncodingFinishedFunc
	System.Void Invoke(System.Boolean successfull, System.Boolean aborted)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_184A3524F
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_184A3500E
        endif
		throw new System.ExecutionEngineException()

		INSN_184A3500E:

		if (local9 == 0)
            goto INSN_184A35036
        endif

		if ( != 2)
            goto INSN_184A3521A
        endif
		successfull = aborted

		INSN_184A35036:

		if ( == 0)
            goto INSN_184A3521A
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_184A3521A
        endif
		  = local10.

		if (successfull != True)
            goto INSN_184A3521A
        endif

		if ( == 0)
            goto INSN_184A3521A
        endif

		if (local10 == 0)
            goto INSN_184A35163
        endif

		if (local10 == 0)
            goto INSN_184A3512C
        endif
		ulong local11 = 0

		if (local11 >= aborted)
            goto INSN_184A350D7
        endif
		local11 += local11

		if ("{il2cpp array field il2cppMethodInfo->}" == )
            goto INSN_184A35110
        endif
		local11 += 1

		INSN_184A350D7:
		  = local11.

		INSN_184A35110:
		successfull += successfull
		 += 312
		 += 

		INSN_184A3512C:
		 += 20
		 += constant14

		INSN_184A35163:

		if (constant14 == 0)
            goto INSN_184A351ED
        endif
		ulong local12 = 0

		if (local12 >= constant13)
            goto INSN_184A351A9
        endif
		local12 += local12
		local12 += 1

		INSN_184A351A9:
		 += 312
		 += 

		INSN_184A351ED:
		 += 312
		 += constant18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_184A3521A:
		local6 += 1

		INSN_184A3524F:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EncodingFinishedFunc
	System.IAsyncResult BeginInvoke(System.Boolean successfull, System.Boolean aborted, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.EncodingFinishedFunc
	System.Void EndInvoke(System.IAsyncResult result)


