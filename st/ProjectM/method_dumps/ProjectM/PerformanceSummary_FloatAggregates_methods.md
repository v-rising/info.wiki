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
                    goto INSN_184B6DD9F
                endif

		        if (single <= )
                    goto INSN_184B6DDA2
                endif

		        INSN_184B6DD9F:

		        INSN_184B6DDA2:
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
                goto INSN_184B6E5B9
            endif
		endif
        
		local1[0] = local1
		System.Single median = this.Median

		if (local1 == 0)
            goto INSN_184B6E4CD
        endif

		if (local1 == 0)
            goto INSN_184B6E5D9
        endif

		INSN_184B6E4CD:
		local1[1] = local1

		if (local1 == 0)
            goto INSN_184B6E521
        endif

		if (local1 == 0)
            goto INSN_184B6E5F9
        endif

		INSN_184B6E521:
		local1[2] = local1
		System.Single single = this.Max

		if (local1 == 0)
            goto INSN_184B6E576
        endif

		if (local1 == 0)
            goto INSN_184B6E619
        endif

		INSN_184B6E576:
		local1[3] = local1

		System.FormattableString formattableString = System.Runtime.CompilerServices.FormattableStringFactory.Create("Average: {0}, median: {1}, min: {2}, max: {3}", local1) //(String format, Object[] arguments)

		System.String string = System.FormattableString.Invariant(formattableString) //(FormattableString formattable)
		return string
		throw new System.NullReferenceException()

		INSN_184B6E5B9:

		INSN_184B6E5D9:

		INSN_184B6E5F9:

		INSN_184B6E619:



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummary_FloatAggregates
	static System.String GetCsvHeader(System.String name)
		System.String[] local1 = new System.String[8]

		if (name != 0)

		    if (local1 == 0)
                goto INSN_184B6E078
            endif
		endif
        
		local1[0] = name

		if ("_average," == 0)
            goto INSN_184B6DED7
        endif

		if ("_average," == 0)
            goto INSN_184B6E098
        endif

		INSN_184B6DED7:
		local1[1] = "_average,"

		if (name == 0)
            goto INSN_184B6DF0D
        endif

		if ("_average," == 0)
            goto INSN_184B6E0B8
        endif

		INSN_184B6DF0D:
		local1[2] = name

		if ("_median," == 0)
            goto INSN_184B6DF51
        endif

		if ("_median," == 0)
            goto INSN_184B6E0D8
        endif

		INSN_184B6DF51:
		local1[3] = "_median,"

		if (name == 0)
            goto INSN_184B6DF87
        endif

		if ("_median," == 0)
            goto INSN_184B6E0F8
        endif

		INSN_184B6DF87:
		local1[4] = name

		if ("_min," == 0)
            goto INSN_184B6DFCB
        endif

		if ("_min," == 0)
            goto INSN_184B6E118
        endif

		INSN_184B6DFCB:
		local1[5] = "_min,"

		if (name == 0)
            goto INSN_184B6E001
        endif

		if ("_min," == 0)
            goto INSN_184B6E138
        endif

		INSN_184B6E001:
		local1[6] = name

		if ("_max" == 0)
            goto INSN_184B6E045
        endif

		if ("_max" == 0)
            goto INSN_184B6E158
        endif

		INSN_184B6E045:
		local1[7] = "_max"

		System.String string = System.String.Concat(local1) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_184B6E078:

		INSN_184B6E098:

		INSN_184B6E0B8:

		INSN_184B6E0D8:

		INSN_184B6E0F8:

		INSN_184B6E118:

		INSN_184B6E138:

		INSN_184B6E158:



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummary_FloatAggregates
	System.String GetCsvRow()
		System.Object[] local1 = new System.Object[4]
		System.Single average = this.Average

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_184B6E359
            endif
		endif
        
		local1[0] = local1
		System.Single median = this.Median

		if (local1 == 0)
            goto INSN_184B6E26D
        endif

		if (local1 == 0)
            goto INSN_184B6E379
        endif

		INSN_184B6E26D:
		local1[1] = local1

		if (local1 == 0)
            goto INSN_184B6E2C1
        endif

		if (local1 == 0)
            goto INSN_184B6E399
        endif

		INSN_184B6E2C1:
		local1[2] = local1
		System.Single single = this.Max

		if (local1 == 0)
            goto INSN_184B6E316
        endif

		if (local1 == 0)
            goto INSN_184B6E3B9
        endif

		INSN_184B6E316:
		local1[3] = local1

		System.FormattableString formattableString = System.Runtime.CompilerServices.FormattableStringFactory.Create("{0},{1},{2},{3}", local1) //(String format, Object[] arguments)

		System.String string = System.FormattableString.Invariant(formattableString) //(FormattableString formattable)
		return string
		throw new System.NullReferenceException()

		INSN_184B6E359:

		INSN_184B6E379:

		INSN_184B6E399:

		INSN_184B6E3B9:


