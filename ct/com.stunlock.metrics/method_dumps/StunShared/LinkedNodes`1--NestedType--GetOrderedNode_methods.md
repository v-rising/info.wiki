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
            goto INSN_1816D6E9F
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_1816D6C0E
        endif
		throw new System.ExecutionEngineException()

		INSN_1816D6C0E:

		if (local8 == 0)
            goto INSN_1816D6C4A
        endif

		if ( != 3)
            goto INSN_1816D6C2D
        endif

		INSN_1816D6C2D:

		INSN_1816D6C4A:

		if ( == 0)
            goto INSN_1816D6E60
        endif
		System.Int64 local9 = 0xFFFF

		if ( == local9)
            goto INSN_1816D6C2D
        endif
		  = local9.

		if (constant6 != 1)
            goto INSN_1816D6C2D
        endif

		if ( == 0)
            goto INSN_1816D6C2D
        endif

		if (local9 == 0)
            goto INSN_1816D6D78
        endif

		if (local9 == 0)
            goto INSN_1816D6D42
        endif
		ulong local10 = 0

		if (local10 >= next)
            goto INSN_1816D6CE7
        endif
		local10 += local10

		if (constant14 == )
            goto INSN_1816D6D26
        endif
		local10 += 1

		INSN_1816D6CE7:
		  = local10.

		INSN_1816D6D26:
		 += constant12
		 += 312
		 += 

		INSN_1816D6D42:
		local10 += 20
		local10 += local10

		INSN_1816D6D78:

		if (constant16 == 0)
            goto INSN_1816D6E25
        endif
		ulong local12 = 0

		if (local12 >= constant15)
            goto INSN_1816D6DD9
        endif
		local12 += local12

		if (constant19 == constant16)
            goto INSN_1816D6E09
        endif
		local12 += 1

		INSN_1816D6DD9:

		INSN_1816D6E09:
		next += next
		 += 312
		 += 

		INSN_1816D6E25:
		 += 312
		 += constant20
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1816D6E60:
		local5 += 1

		INSN_1816D6E9F:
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


