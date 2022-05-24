Type: ListNodeId


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListNodeId
	static StunMetrics.Collections.ListNodeId get_Empty()
		ulong local0 = 0
		return local0



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListNodeId
	static System.Boolean op_Equality(StunMetrics.Collections.ListNodeId a, StunMetrics.Collections.ListNodeId b)

		if (a != b)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 = a == b
		return local3



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListNodeId
	static System.Boolean op_Inequality(StunMetrics.Collections.ListNodeId a, StunMetrics.Collections.ListNodeId b)

		if (a != b)
		    return True
		endif
        
		System.Boolean local2 = a != b
		return local2



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListNodeId
	System.Boolean Equals(System.Object obj)

		if (obj == 0)
		    ulong local2 = 0
		    return local2
		endif
        
		local3 = obj

		if (local3 == constant10)
		    System.Boolean local4 = local3 == constant10
		    return local4



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListNodeId
	System.Boolean Equals(StunMetrics.Collections.ListNodeId id)

		if (id != constant1)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 = id == constant1
		return local3



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListNodeId
	System.Int32 GetHashCode()
		System.Byte generation = this.Generation
		return generation



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListNodeId
	System.String ToString()
		System.String[] local1 = new System.String[5]

		if ("{ Id: " != 0)

		    if ("{ Id: " == 0)
                goto INSN_1825950A1
            endif
		endif
        
		local1[0] = "{ Id: "

		System.String string = this.ToString()

		if (string == 0)
            goto INSN_182594F9D
        endif

		if (string == 0)
            goto INSN_1825950C1
        endif

		INSN_182594F9D:
		local1[1] = string

		if (" Gen: " == 0)
            goto INSN_182594FE1
        endif

		if (" Gen: " == 0)
            goto INSN_1825950E1
        endif

		INSN_182594FE1:
		local1[2] = " Gen: "

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_182595025
        endif

		if (string2 == 0)
            goto INSN_182595101
        endif

		INSN_182595025:
		local1[3] = string2

		if ("}" == 0)
            goto INSN_182595069
        endif

		if ("}" == 0)
            goto INSN_182595121
        endif

		INSN_182595069:
		local1[4] = "}"

		System.String string3 = System.String.Concat(local1) //(String[] values)
		return string3
		throw new System.NullReferenceException()

		INSN_1825950A1:

		INSN_1825950C1:

		INSN_1825950E1:

		INSN_182595101:

		INSN_182595121:


