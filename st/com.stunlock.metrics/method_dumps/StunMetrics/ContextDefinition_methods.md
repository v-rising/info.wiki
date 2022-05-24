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
                    goto INSN_18258F6FB
                endif
		          = .

		        if ( != value)
                    goto INSN_18258F6FB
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
                goto INSN_18258FA37
            endif
		endif
        
		local2[0] = "["
		System.String contextName = this.ContextName

		if (contextName == 0)
            goto INSN_18258F8EB
        endif

		if ("[" == 0)
            goto INSN_18258FA57
        endif

		INSN_18258F8EB:
		local2[1] = contextName

		if (", Parent: " == 0)
            goto INSN_18258F92F
        endif

		if (", Parent: " == 0)
            goto INSN_18258FA77
        endif

		INSN_18258F92F:
		local2[2] = ", Parent: "

		if (", Parent: " == 0)
            goto INSN_18258F996
        endif

		T value = .Value
		  = .

		System.String string = .ToString()

		INSN_18258F996:

		if ("None" == 0)
            goto INSN_18258F9BA
        endif

		if (string == 0)
            goto INSN_18258FA97
        endif

		INSN_18258F9BA:
		local2[3] = "None"

		if ("]" == 0)
            goto INSN_18258F9FE
        endif

		if ("]" == 0)
            goto INSN_18258FAB7
        endif

		INSN_18258F9FE:
		local2[4] = "]"

		System.String string2 = System.String.Concat(local2) //(String[] values)
		return string2
		throw new System.NullReferenceException()

		INSN_18258FA37:

		INSN_18258FA57:

		INSN_18258FA77:

		INSN_18258FA97:

		INSN_18258FAB7:


