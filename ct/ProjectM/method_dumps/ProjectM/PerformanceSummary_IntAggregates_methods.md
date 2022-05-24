Type: PerformanceSummary_IntAggregates


	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummary_IntAggregates
	System.Void Calculate(Unity.Collections.NativeArray`1<System.Int32> array)
		this.Max = 2147483648

		Unity.Collections.NativeSortExtension.Sort<System.Int32>()
		System.Int32 m_Length = array.m_Length
		ulong local4 = 0

		if (m_Length > 0)
		    System.Int32 int32 = this.Max
		    //UNKNOWN CLASS OFFSET READ HERE
		    local4 += 
		    this.Min = constant8
		    this.Max = int32

		    if (int32 == )
		    endif
            
		    System.UInt64 local7 = (System.UInt64) local4 / 600
		    local7 += local7
		    this.Average = local7
		    m_Length -= local7
		    //UNKNOWN CLASS OFFSET READ HERE
		    this.Median = m_Length
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummary_IntAggregates
	System.String ToString()
		System.Object[] local1 = new System.Object[4]
		System.Int32 average = this.Average

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_182ACECE9
            endif
		endif
        
		local1[0] = local1
		System.Int32 median = this.Median

		if (median == 0)
            goto INSN_182ACEC05
        endif

		if (median == 0)
            goto INSN_182ACED09
        endif

		INSN_182ACEC05:
		local1[1] = median

		if (constant23 == 0)
            goto INSN_182ACEC55
        endif

		if (constant23 == 0)
            goto INSN_182ACED29
        endif

		INSN_182ACEC55:
		local1[2] = constant23
		System.Int32 int32 = this.Max

		if (int32 == 0)
            goto INSN_182ACECA6
        endif

		if (int32 == 0)
            goto INSN_182ACED49
        endif

		INSN_182ACECA6:
		local1[3] = int32

		System.FormattableString formattableString = System.Runtime.CompilerServices.FormattableStringFactory.Create("Average: {0}, median: {1}, min: {2}, max: {3}", local1) //(String format, Object[] arguments)

		System.String string = System.FormattableString.Invariant(formattableString) //(FormattableString formattable)
		return string
		throw new System.NullReferenceException()

		INSN_182ACECE9:

		INSN_182ACED09:

		INSN_182ACED29:

		INSN_182ACED49:



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummary_IntAggregates
	static System.String GetCsvHeader(System.String name)
		System.String[] local1 = new System.String[8]

		if (name != 0)

		    if (local1 == 0)
                goto INSN_182ACE7C8
            endif
		endif
        
		local1[0] = name

		if ("_average," == 0)
            goto INSN_182ACE627
        endif

		if ("_average," == 0)
            goto INSN_182ACE7E8
        endif

		INSN_182ACE627:
		local1[1] = "_average,"

		if (name == 0)
            goto INSN_182ACE65D
        endif

		if ("_average," == 0)
            goto INSN_182ACE808
        endif

		INSN_182ACE65D:
		local1[2] = name

		if ("_median," == 0)
            goto INSN_182ACE6A1
        endif

		if ("_median," == 0)
            goto INSN_182ACE828
        endif

		INSN_182ACE6A1:
		local1[3] = "_median,"

		if (name == 0)
            goto INSN_182ACE6D7
        endif

		if ("_median," == 0)
            goto INSN_182ACE848
        endif

		INSN_182ACE6D7:
		local1[4] = name

		if ("_min," == 0)
            goto INSN_182ACE71B
        endif

		if ("_min," == 0)
            goto INSN_182ACE868
        endif

		INSN_182ACE71B:
		local1[5] = "_min,"

		if (name == 0)
            goto INSN_182ACE751
        endif

		if ("_min," == 0)
            goto INSN_182ACE888
        endif

		INSN_182ACE751:
		local1[6] = name

		if ("_max" == 0)
            goto INSN_182ACE795
        endif

		if ("_max" == 0)
            goto INSN_182ACE8A8
        endif

		INSN_182ACE795:
		local1[7] = "_max"

		System.String string = System.String.Concat(local1) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_182ACE7C8:

		INSN_182ACE7E8:

		INSN_182ACE808:

		INSN_182ACE828:

		INSN_182ACE848:

		INSN_182ACE868:

		INSN_182ACE888:

		INSN_182ACE8A8:



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummary_IntAggregates
	System.String GetCsvRow()
		System.Object[] local1 = new System.Object[4]
		System.Int32 average = this.Average

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_182ACEA99
            endif
		endif
        
		local1[0] = local1
		System.Int32 median = this.Median

		if (median == 0)
            goto INSN_182ACE9B5
        endif

		if (median == 0)
            goto INSN_182ACEAB9
        endif

		INSN_182ACE9B5:
		local1[1] = median

		if (constant23 == 0)
            goto INSN_182ACEA05
        endif

		if (constant23 == 0)
            goto INSN_182ACEAD9
        endif

		INSN_182ACEA05:
		local1[2] = constant23
		System.Int32 int32 = this.Max

		if (int32 == 0)
            goto INSN_182ACEA56
        endif

		if (int32 == 0)
            goto INSN_182ACEAF9
        endif

		INSN_182ACEA56:
		local1[3] = int32

		System.FormattableString formattableString = System.Runtime.CompilerServices.FormattableStringFactory.Create("{0},{1},{2},{3}", local1) //(String format, Object[] arguments)

		System.String string = System.FormattableString.Invariant(formattableString) //(FormattableString formattable)
		return string
		throw new System.NullReferenceException()

		INSN_182ACEA99:

		INSN_182ACEAB9:

		INSN_182ACEAD9:

		INSN_182ACEAF9:


