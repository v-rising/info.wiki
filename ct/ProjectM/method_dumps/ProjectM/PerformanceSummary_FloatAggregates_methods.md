Type: PerformanceSummary_FloatAggregates


	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummary_FloatAggregates
	System.Void Calculate(Unity.Collections.NativeArray`1<System.Single> array)
		this.Max = -3.4028235E+38

		Unity.Collections.NativeSortExtension.Sort<System.Single>()
		System.Int32 m_Length = array.m_Length

		if (m_Length > 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    if ( == 0)

		        if ( <= constant9)
		        endif
                
		        this.Min = constant9
		        System.Single single = this.Max

		        [instruction error - managed method being called is null]

		        if ( != 0)
                    goto INSN_182ACDBDF
                endif

		        if (single <= )
                    goto INSN_182ACDBE2
                endif

		        INSN_182ACDBDF:

		        INSN_182ACDBE2:
		         += 4
		        this.Max = single

		        if (single == )
		        endif
                
		        System.Single local8 = local4 / 600
		        System.Int32 m_Length2 = array.m_Length
		        m_Length2 -= Sort
		        this.Average = local8
		        //UNKNOWN CLASS OFFSET READ HERE
		        this.Median = m_Length2
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummary_FloatAggregates
	System.String ToString()
		System.Object[] local1 = new System.Object[4]
		System.Single average = this.Average

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_182ACE3F9
            endif
		endif
        
		local1[0] = local1
		System.Single median = this.Median

		if (local1 == 0)
            goto INSN_182ACE30D
        endif

		if (local1 == 0)
            goto INSN_182ACE419
        endif

		INSN_182ACE30D:
		local1[1] = local1

		if (local1 == 0)
            goto INSN_182ACE361
        endif

		if (local1 == 0)
            goto INSN_182ACE439
        endif

		INSN_182ACE361:
		local1[2] = local1
		System.Single single = this.Max

		if (local1 == 0)
            goto INSN_182ACE3B6
        endif

		if (local1 == 0)
            goto INSN_182ACE459
        endif

		INSN_182ACE3B6:
		local1[3] = local1

		System.FormattableString formattableString = System.Runtime.CompilerServices.FormattableStringFactory.Create("Average: {0}, median: {1}, min: {2}, max: {3}", local1) //(String format, Object[] arguments)

		System.String string = System.FormattableString.Invariant(formattableString) //(FormattableString formattable)
		return string
		throw new System.NullReferenceException()

		INSN_182ACE3F9:

		INSN_182ACE419:

		INSN_182ACE439:

		INSN_182ACE459:



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummary_FloatAggregates
	static System.String GetCsvHeader(System.String name)
		System.String[] local1 = new System.String[8]

		if (name != 0)

		    if (local1 == 0)
                goto INSN_182ACDEB8
            endif
		endif
        
		local1[0] = name

		if ("_average," == 0)
            goto INSN_182ACDD17
        endif

		if ("_average," == 0)
            goto INSN_182ACDED8
        endif

		INSN_182ACDD17:
		local1[1] = "_average,"

		if (name == 0)
            goto INSN_182ACDD4D
        endif

		if ("_average," == 0)
            goto INSN_182ACDEF8
        endif

		INSN_182ACDD4D:
		local1[2] = name

		if ("_median," == 0)
            goto INSN_182ACDD91
        endif

		if ("_median," == 0)
            goto INSN_182ACDF18
        endif

		INSN_182ACDD91:
		local1[3] = "_median,"

		if (name == 0)
            goto INSN_182ACDDC7
        endif

		if ("_median," == 0)
            goto INSN_182ACDF38
        endif

		INSN_182ACDDC7:
		local1[4] = name

		if ("_min," == 0)
            goto INSN_182ACDE0B
        endif

		if ("_min," == 0)
            goto INSN_182ACDF58
        endif

		INSN_182ACDE0B:
		local1[5] = "_min,"

		if (name == 0)
            goto INSN_182ACDE41
        endif

		if ("_min," == 0)
            goto INSN_182ACDF78
        endif

		INSN_182ACDE41:
		local1[6] = name

		if ("_max" == 0)
            goto INSN_182ACDE85
        endif

		if ("_max" == 0)
            goto INSN_182ACDF98
        endif

		INSN_182ACDE85:
		local1[7] = "_max"

		System.String string = System.String.Concat(local1) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_182ACDEB8:

		INSN_182ACDED8:

		INSN_182ACDEF8:

		INSN_182ACDF18:

		INSN_182ACDF38:

		INSN_182ACDF58:

		INSN_182ACDF78:

		INSN_182ACDF98:



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummary_FloatAggregates
	System.String GetCsvRow()
		System.Object[] local1 = new System.Object[4]
		System.Single average = this.Average

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_182ACE199
            endif
		endif
        
		local1[0] = local1
		System.Single median = this.Median

		if (local1 == 0)
            goto INSN_182ACE0AD
        endif

		if (local1 == 0)
            goto INSN_182ACE1B9
        endif

		INSN_182ACE0AD:
		local1[1] = local1

		if (local1 == 0)
            goto INSN_182ACE101
        endif

		if (local1 == 0)
            goto INSN_182ACE1D9
        endif

		INSN_182ACE101:
		local1[2] = local1
		System.Single single = this.Max

		if (local1 == 0)
            goto INSN_182ACE156
        endif

		if (local1 == 0)
            goto INSN_182ACE1F9
        endif

		INSN_182ACE156:
		local1[3] = local1

		System.FormattableString formattableString = System.Runtime.CompilerServices.FormattableStringFactory.Create("{0},{1},{2},{3}", local1) //(String format, Object[] arguments)

		System.String string = System.FormattableString.Invariant(formattableString) //(FormattableString formattable)
		return string
		throw new System.NullReferenceException()

		INSN_182ACE199:

		INSN_182ACE1B9:

		INSN_182ACE1D9:

		INSN_182ACE1F9:


