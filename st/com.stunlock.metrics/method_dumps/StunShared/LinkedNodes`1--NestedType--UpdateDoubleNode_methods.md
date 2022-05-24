Type: UpdateDoubleNode


	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/UpdateDoubleNode
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/UpdateDoubleNode
	System.Void Invoke(Node node, System.Nullable`1<Node> previous, System.Nullable`1<Node> next)
		  = this.

		if ( != 0)
		     += 32
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_184D2B4C1
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_184D2B0EE
        endif
		throw new System.ExecutionEngineException()

		INSN_184D2B0EE:

		if (local7 == 0)
            goto INSN_184D2B179
        endif
		System.Boolean has_value = next.has_value

		if ( != 3)
            goto INSN_184D2B13C
        endif
		System.Boolean has_value2 = previous.has_value

		INSN_184D2B13C:
		System.Boolean has_value3 = previous.has_value

		INSN_184D2B179:

		if ( == 0)
            goto INSN_184D2B457
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_184D2B41A
        endif
		  = local11.

		if (local6 != 1)
            goto INSN_184D2B41A
        endif

		if ( == 0)
            goto INSN_184D2B41A
        endif

		if (local11 == 0)
            goto INSN_184D2B2F2
        endif

		if (local11 == 0)
            goto INSN_184D2B298
        endif
		ulong local12 = 0

		if (local12 >= constant9)
            goto INSN_184D2B219
        endif
		local12 += local12
		local12 += 1

		INSN_184D2B219:
		  = local12.
		System.Boolean has_value4 = previous.has_value
		local11 += local11
		this += 

		INSN_184D2B298:
		has_value4 += has_value4

		INSN_184D2B2F2:

		if (this == 0)
            goto INSN_184D2B3BC
        endif
		ulong local17 = 0

		if (local17 >= constant17)
            goto INSN_184D2B349
        endif
		local17 += local17
		local17 += 1

		INSN_184D2B349:
		System.Boolean has_value5 = previous.has_value
		  = this.
		this += this
		this += 

		INSN_184D2B3BC:
		System.Boolean has_value6 = previous.has_value
		 += this
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_184D2B41A:

		INSN_184D2B457:
		local5 += 1

		INSN_184D2B4C1:
		return



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/UpdateDoubleNode
	System.IAsyncResult BeginInvoke(Node node, System.Nullable`1<Node> previous, System.Nullable`1<Node> next, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/UpdateDoubleNode
	System.Void EndInvoke(System.IAsyncResult result)


