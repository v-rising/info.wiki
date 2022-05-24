Type: MetricId


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricId
	System.Void .ctor(StunMetrics.ContextId contextId, System.Int32 metricIdentifier)
		  = contextId.
		this. = 
		this.MetricIdentifier = metricIdentifier
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricId
	System.Boolean Equals(System.Object obj)

		if (obj != 0)
		      = this.
		    local2 = obj

		    if (MetricId == constant9)
		          = this.

		        if ( == constant8)
		            System.Boolean local4 = this.MetricIdentifier == constant8
		            return local4
		        endif
                
		        ulong local5 = 0
		        return local5



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricId
	System.Boolean Equals(StunMetrics.Metrics.MetricId id)
		  = this.

		if (il2cppMethodInfo == constant2)
		      = this.

		    if ( == constant2)
		        System.Boolean local4 = this.MetricIdentifier == constant2
		        return local4
		    endif
            
		    ulong local5 = 0
		    return local5



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricId
	System.Int32 GetHashCode()
		  = this.
		System.Int32 metricIdentifier = this.MetricIdentifier

		[instruction error - managed method being called is null]
		System.Int64 local3 = constant2 * 23
		metricIdentifier += local3
		return metricIdentifier



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricId
	System.String ToString()
		ulong local1 = 0
		System.Int32 7 = 7
		System.String[] local2 = new System.String[0]

		if ("{ Metric: '" != 0)

		    if ("{ Metric: '" == 0)
                goto INSN_182596959
            endif
		endif
        
		local2[0] = "{ Metric: '"
		System.Int32 metricIdentifier = this.MetricIdentifier

		System.String string = .ToString()

		if (string == 0)
            goto INSN_18259679E
        endif

		if (string == 0)
            goto INSN_182596979
        endif

		INSN_18259679E:
		local2[1] = string

		if ("', ContextId: " == 0)
            goto INSN_1825967E2
        endif

		if ("', ContextId: " == 0)
            goto INSN_182596999
        endif

		INSN_1825967E2:
		local2[2] = "', ContextId: "
		  = this.

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_18259683C
        endif

		if (string2 == 0)
            goto INSN_1825969B9
        endif

		INSN_18259683C:
		local2[3] = string2

		if (", " == 0)
            goto INSN_182596880
        endif

		if (", " == 0)
            goto INSN_1825969D9
        endif

		INSN_182596880:
		local2[4] = ", "

		System.String string3 = .ToString()

		if (string3 == 0)
            goto INSN_1825968DC
        endif

		if (string3 == 0)
            goto INSN_1825969F9
        endif

		INSN_1825968DC:
		local2[5] = string3

		if ("}" == 0)
            goto INSN_182596920
        endif

		if ("}" == 0)
            goto INSN_182596A19
        endif

		INSN_182596920:
		local2[6] = "}"

		System.String string4 = System.String.Concat(local2) //(String[] values)
		return string4
		throw new System.NullReferenceException()

		INSN_182596959:

		INSN_182596979:

		INSN_182596999:

		INSN_1825969B9:

		INSN_1825969D9:

		INSN_1825969F9:

		INSN_182596A19:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricId
	static System.Void .cctor()
		StunMetrics.Metrics.MetricId.EqualityComparer = MetricId
		return


