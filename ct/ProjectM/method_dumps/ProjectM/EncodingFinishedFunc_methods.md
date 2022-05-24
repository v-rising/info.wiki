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
            goto INSN_1824FDD9F
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_1824FDB5E
        endif
		throw new System.ExecutionEngineException()

		INSN_1824FDB5E:

		if (local9 == 0)
            goto INSN_1824FDB86
        endif

		if ( != 2)
            goto INSN_1824FDD6A
        endif
		successfull = aborted

		INSN_1824FDB86:

		if ( == 0)
            goto INSN_1824FDD6A
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_1824FDD6A
        endif
		  = local10.

		if (successfull != True)
            goto INSN_1824FDD6A
        endif

		if ( == 0)
            goto INSN_1824FDD6A
        endif

		if (local10 == 0)
            goto INSN_1824FDCB3
        endif

		if (local10 == 0)
            goto INSN_1824FDC7C
        endif
		ulong local11 = 0

		if (local11 >= aborted)
            goto INSN_1824FDC27
        endif
		local11 += local11

		if ("{il2cpp array field il2cppMethodInfo->}" == )
            goto INSN_1824FDC60
        endif
		local11 += 1

		INSN_1824FDC27:
		  = local11.

		INSN_1824FDC60:
		successfull += successfull
		 += 312
		 += 

		INSN_1824FDC7C:
		 += 20
		 += constant14

		INSN_1824FDCB3:

		if (constant14 == 0)
            goto INSN_1824FDD3D
        endif
		ulong local12 = 0

		if (local12 >= constant13)
            goto INSN_1824FDCF9
        endif
		local12 += local12
		local12 += 1

		INSN_1824FDCF9:
		 += 312
		 += 

		INSN_1824FDD3D:
		 += 312
		 += constant18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1824FDD6A:
		local6 += 1

		INSN_1824FDD9F:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EncodingFinishedFunc
	System.IAsyncResult BeginInvoke(System.Boolean successfull, System.Boolean aborted, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.EncodingFinishedFunc
	System.Void EndInvoke(System.IAsyncResult result)


