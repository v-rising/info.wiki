Type: GetNextNode


	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/GetNextNode
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/GetNextNode
	Node Invoke(Node node)
		  = this.
		ulong local2 = 0

		if ( != 0)
		else
		    System.Int64 local3 = 1
		endif
        

		if (local3 == 0)
            goto INSN_183E40C4E
        endif
		System.Int64 local5 = 0xFFFF

		if ( != local5)
            goto INSN_183E40A1E
        endif
		throw new System.ExecutionEngineException()

		INSN_183E40A1E:

		if (local6 == 0)
            goto INSN_183E40A4C
        endif

		if ( != 1)
            goto INSN_183E40A3A
        endif

		INSN_183E40A3A:

		INSN_183E40A4C:

		if ( == 0)
            goto INSN_183E40C0F
        endif

		if ( == local5)
            goto INSN_183E40A3A
        endif
		  = local6.

		if (constant6 != 1)
            goto INSN_183E40A3A
        endif

		if ( == local2)
            goto INSN_183E40A3A
        endif

		if (local6 == 0)
            goto INSN_183E40B55
        endif

		if (local6 == 0)
            goto INSN_183E40B27
        endif

		if (local2 >= il2cppMethodInfo)
            goto INSN_183E40AD7
        endif
		local2 += local2

		if ( == null)
            goto INSN_183E40B0B
        endif
		local2 += 1

		INSN_183E40AD7:
		  = local2.
		System.Int64 local7 = 0xFFFF

		INSN_183E40B0B:
		 += constant11
		local7 += 312
		local7 += 

		INSN_183E40B27:
		local2 += 20
		local2 += local2

		INSN_183E40B55:

		if (local7 == 0)
            goto INSN_183E40BE5
        endif

		if (local2 >= constant14)
            goto INSN_183E40BA7
        endif
		local2 += local2

		if (constant17 == local7)
            goto INSN_183E40BC9
        endif
		local2 += 1

		INSN_183E40BA7:
		  = local2.
		System.Int64 local8 = 0xFFFF

		INSN_183E40BC9:
		 += constant16
		local8 += 312
		local8 += 

		INSN_183E40BE5:
		local8 += 312
		 += local8
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183E40C0F:
		local2 += 1
		return local8

		INSN_183E40C4E:
		return local2



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/GetNextNode
	System.IAsyncResult BeginInvoke(Node node, System.AsyncCallback callback, System.Object object)
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/GetNextNode
	Node EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


