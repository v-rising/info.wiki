Type: GetOrderedNode


	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/GetOrderedNode
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/GetOrderedNode
	System.Void Invoke(Node node, Node& next, System.Int32& order)
		  = this.

		if ( != 0)
		     += 32
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_1827ABDEF
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_1827ABB5E
        endif
		throw new System.ExecutionEngineException()

		INSN_1827ABB5E:

		if (local8 == 0)
            goto INSN_1827ABB9A
        endif

		if ( != 3)
            goto INSN_1827ABB7D
        endif

		INSN_1827ABB7D:

		INSN_1827ABB9A:

		if ( == 0)
            goto INSN_1827ABDB0
        endif
		System.Int64 local9 = 0xFFFF

		if ( == local9)
            goto INSN_1827ABB7D
        endif
		  = local9.

		if (constant6 != 1)
            goto INSN_1827ABB7D
        endif

		if ( == 0)
            goto INSN_1827ABB7D
        endif

		if (local9 == 0)
            goto INSN_1827ABCC8
        endif

		if (local9 == 0)
            goto INSN_1827ABC92
        endif
		ulong local10 = 0

		if (local10 >= next)
            goto INSN_1827ABC37
        endif
		local10 += local10

		if (constant14 == )
            goto INSN_1827ABC76
        endif
		local10 += 1

		INSN_1827ABC37:
		  = local10.

		INSN_1827ABC76:
		 += constant12
		 += 312
		 += 

		INSN_1827ABC92:
		local10 += 20
		local10 += local10

		INSN_1827ABCC8:

		if (constant16 == 0)
            goto INSN_1827ABD75
        endif
		ulong local12 = 0

		if (local12 >= constant15)
            goto INSN_1827ABD29
        endif
		local12 += local12

		if (constant19 == constant16)
            goto INSN_1827ABD59
        endif
		local12 += 1

		INSN_1827ABD29:

		INSN_1827ABD59:
		next += next
		 += 312
		 += 

		INSN_1827ABD75:
		 += 312
		 += constant20
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1827ABDB0:
		local5 += 1

		INSN_1827ABDEF:
		return



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/GetOrderedNode
	System.IAsyncResult BeginInvoke(Node node, Node& next, System.Int32& order, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/GetOrderedNode
	System.Void EndInvoke(Node& next, System.Int32& order, System.IAsyncResult result)
		return


