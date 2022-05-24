Type: ContextDefinition


	Generated Pseudocode:

	Declaring Type: StunMetrics.ContextDefinition
	System.Void .ctor(System.String contextName, StunShared.Optional`1<StunMetrics.ContextId> parentContextId)
		this.ContextName = contextName
		this.ParentContextId = constant2
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.ContextDefinition
	System.Boolean Equals(StunMetrics.ContextDefinition other)

		if (constant5 == constant6)

		    if (constant6 != 0)

		        T value = .Value
		          = .

		        T value2 = .Value
		          = .

		        if (constant17 != constant16)
                    goto INSN_183F393FB
                endif
		          = .

		        if ( != value)
                    goto INSN_183F393FB
                endif
		    endif
            
		    System.String contextName = this.ContextName

		    [instruction error - managed method being called is null]
		    return constant6
		endif
        
		ulong local10 = 0
		return local10



	Generated Pseudocode:

	Declaring Type: StunMetrics.ContextDefinition
	System.Int32 GetHashCode()
		System.String contextName = this.ContextName
		ulong local2 = 0

		System.Int32 hashCode = contextName.GetHashCode()
		System.Int64 local4 = hashCode * 23

		if (constant9 != 0)

		    T value = .Value
		      = .
		    return value
		endif
        
		return hashCode
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.ContextDefinition
	System.String ToString()
		ulong local1 = 0
		System.Int32 5 = 5
		System.String[] local2 = new System.String[0]

		if ("[" != 0)

		    if ("[" == 0)
                goto INSN_183F39737
            endif
		endif
        
		local2[0] = "["
		System.String contextName = this.ContextName

		if (contextName == 0)
            goto INSN_183F395EB
        endif

		if ("[" == 0)
            goto INSN_183F39757
        endif

		INSN_183F395EB:
		local2[1] = contextName

		if (", Parent: " == 0)
            goto INSN_183F3962F
        endif

		if (", Parent: " == 0)
            goto INSN_183F39777
        endif

		INSN_183F3962F:
		local2[2] = ", Parent: "

		if (", Parent: " == 0)
            goto INSN_183F39696
        endif

		T value = .Value
		  = .

		System.String string = .ToString()

		INSN_183F39696:

		if ("None" == 0)
            goto INSN_183F396BA
        endif

		if (string == 0)
            goto INSN_183F39797
        endif

		INSN_183F396BA:
		local2[3] = "None"

		if ("]" == 0)
            goto INSN_183F396FE
        endif

		if ("]" == 0)
            goto INSN_183F397B7
        endif

		INSN_183F396FE:
		local2[4] = "]"

		System.String string2 = System.String.Concat(local2) //(String[] values)
		return string2
		throw new System.NullReferenceException()

		INSN_183F39737:

		INSN_183F39757:

		INSN_183F39777:

		INSN_183F39797:

		INSN_183F397B7:


