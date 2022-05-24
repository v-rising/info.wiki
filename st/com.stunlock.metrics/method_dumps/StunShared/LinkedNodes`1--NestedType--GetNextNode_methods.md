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
            goto INSN_18243499E
        endif
		System.Int64 local5 = 0xFFFF

		if ( != local5)
            goto INSN_18243476E
        endif
		throw new System.ExecutionEngineException()

		INSN_18243476E:

		if (local6 == 0)
            goto INSN_18243479C
        endif

		if ( != 1)
            goto INSN_18243478A
        endif

		INSN_18243478A:

		INSN_18243479C:

		if ( == 0)
            goto INSN_18243495F
        endif

		if ( == local5)
            goto INSN_18243478A
        endif
		  = local6.

		if (constant6 != 1)
            goto INSN_18243478A
        endif

		if ( == local2)
            goto INSN_18243478A
        endif

		if (local6 == 0)
            goto INSN_1824348A5
        endif

		if (local6 == 0)
            goto INSN_182434877
        endif

		if (local2 >= il2cppMethodInfo)
            goto INSN_182434827
        endif
		local2 += local2

		if ( == null)
            goto INSN_18243485B
        endif
		local2 += 1

		INSN_182434827:
		  = local2.
		System.Int64 local7 = 0xFFFF

		INSN_18243485B:
		 += constant11
		local7 += 312
		local7 += 

		INSN_182434877:
		local2 += 20
		local2 += local2

		INSN_1824348A5:

		if (local7 == 0)
            goto INSN_182434935
        endif

		if (local2 >= constant14)
            goto INSN_1824348F7
        endif
		local2 += local2

		if (constant17 == local7)
            goto INSN_182434919
        endif
		local2 += 1

		INSN_1824348F7:
		  = local2.
		System.Int64 local8 = 0xFFFF

		INSN_182434919:
		 += constant16
		local8 += 312
		local8 += 

		INSN_182434935:
		local8 += 312
		 += local8
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18243495F:
		local2 += 1
		return local8

		INSN_18243499E:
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


