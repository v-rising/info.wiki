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
            goto INSN_181F02591
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_181F021BE
        endif
		throw new System.ExecutionEngineException()

		INSN_181F021BE:

		if (local7 == 0)
            goto INSN_181F02249
        endif
		System.Boolean has_value = next.has_value

		if ( != 3)
            goto INSN_181F0220C
        endif
		System.Boolean has_value2 = previous.has_value

		INSN_181F0220C:
		System.Boolean has_value3 = previous.has_value

		INSN_181F02249:

		if ( == 0)
            goto INSN_181F02527
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_181F024EA
        endif
		  = local11.

		if (local6 != 1)
            goto INSN_181F024EA
        endif

		if ( == 0)
            goto INSN_181F024EA
        endif

		if (local11 == 0)
            goto INSN_181F023C2
        endif

		if (local11 == 0)
            goto INSN_181F02368
        endif
		ulong local12 = 0

		if (local12 >= constant9)
            goto INSN_181F022E9
        endif
		local12 += local12
		local12 += 1

		INSN_181F022E9:
		  = local12.
		System.Boolean has_value4 = previous.has_value
		local11 += local11
		this += 

		INSN_181F02368:
		has_value4 += has_value4

		INSN_181F023C2:

		if (this == 0)
            goto INSN_181F0248C
        endif
		ulong local17 = 0

		if (local17 >= constant17)
            goto INSN_181F02419
        endif
		local17 += local17
		local17 += 1

		INSN_181F02419:
		System.Boolean has_value5 = previous.has_value
		  = this.
		this += this
		this += 

		INSN_181F0248C:
		System.Boolean has_value6 = previous.has_value
		 += this
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181F024EA:

		INSN_181F02527:
		local5 += 1

		INSN_181F02591:
		return



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/UpdateDoubleNode
	System.IAsyncResult BeginInvoke(Node node, System.Nullable`1<Node> previous, System.Nullable`1<Node> next, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/UpdateDoubleNode
	System.Void EndInvoke(System.IAsyncResult result)


