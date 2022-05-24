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
                goto INSN_184B6EEA9
            endif
		endif
        
		local1[0] = local1
		System.Int32 median = this.Median

		if (median == 0)
            goto INSN_184B6EDC5
        endif

		if (median == 0)
            goto INSN_184B6EEC9
        endif

		INSN_184B6EDC5:
		local1[1] = median

		if (constant23 == 0)
            goto INSN_184B6EE15
        endif

		if (constant23 == 0)
            goto INSN_184B6EEE9
        endif

		INSN_184B6EE15:
		local1[2] = constant23
		System.Int32 int32 = this.Max

		if (int32 == 0)
            goto INSN_184B6EE66
        endif

		if (int32 == 0)
            goto INSN_184B6EF09
        endif

		INSN_184B6EE66:
		local1[3] = int32

		System.FormattableString formattableString = System.Runtime.CompilerServices.FormattableStringFactory.Create("Average: {0}, median: {1}, min: {2}, max: {3}", local1) //(String format, Object[] arguments)

		System.String string = System.FormattableString.Invariant(formattableString) //(FormattableString formattable)
		return string
		throw new System.NullReferenceException()

		INSN_184B6EEA9:

		INSN_184B6EEC9:

		INSN_184B6EEE9:

		INSN_184B6EF09:



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummary_IntAggregates
	static System.String GetCsvHeader(System.String name)
		System.String[] local1 = new System.String[8]

		if (name != 0)

		    if (local1 == 0)
                goto INSN_184B6E988
            endif
		endif
        
		local1[0] = name

		if ("_average," == 0)
            goto INSN_184B6E7E7
        endif

		if ("_average," == 0)
            goto INSN_184B6E9A8
        endif

		INSN_184B6E7E7:
		local1[1] = "_average,"

		if (name == 0)
            goto INSN_184B6E81D
        endif

		if ("_average," == 0)
            goto INSN_184B6E9C8
        endif

		INSN_184B6E81D:
		local1[2] = name

		if ("_median," == 0)
            goto INSN_184B6E861
        endif

		if ("_median," == 0)
            goto INSN_184B6E9E8
        endif

		INSN_184B6E861:
		local1[3] = "_median,"

		if (name == 0)
            goto INSN_184B6E897
        endif

		if ("_median," == 0)
            goto INSN_184B6EA08
        endif

		INSN_184B6E897:
		local1[4] = name

		if ("_min," == 0)
            goto INSN_184B6E8DB
        endif

		if ("_min," == 0)
            goto INSN_184B6EA28
        endif

		INSN_184B6E8DB:
		local1[5] = "_min,"

		if (name == 0)
            goto INSN_184B6E911
        endif

		if ("_min," == 0)
            goto INSN_184B6EA48
        endif

		INSN_184B6E911:
		local1[6] = name

		if ("_max" == 0)
            goto INSN_184B6E955
        endif

		if ("_max" == 0)
            goto INSN_184B6EA68
        endif

		INSN_184B6E955:
		local1[7] = "_max"

		System.String string = System.String.Concat(local1) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_184B6E988:

		INSN_184B6E9A8:

		INSN_184B6E9C8:

		INSN_184B6E9E8:

		INSN_184B6EA08:

		INSN_184B6EA28:

		INSN_184B6EA48:

		INSN_184B6EA68:



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummary_IntAggregates
	System.String GetCsvRow()
		System.Object[] local1 = new System.Object[4]
		System.Int32 average = this.Average

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_184B6EC59
            endif
		endif
        
		local1[0] = local1
		System.Int32 median = this.Median

		if (median == 0)
            goto INSN_184B6EB75
        endif

		if (median == 0)
            goto INSN_184B6EC79
        endif

		INSN_184B6EB75:
		local1[1] = median

		if (constant23 == 0)
            goto INSN_184B6EBC5
        endif

		if (constant23 == 0)
            goto INSN_184B6EC99
        endif

		INSN_184B6EBC5:
		local1[2] = constant23
		System.Int32 int32 = this.Max

		if (int32 == 0)
            goto INSN_184B6EC16
        endif

		if (int32 == 0)
            goto INSN_184B6ECB9
        endif

		INSN_184B6EC16:
		local1[3] = int32

		System.FormattableString formattableString = System.Runtime.CompilerServices.FormattableStringFactory.Create("{0},{1},{2},{3}", local1) //(String format, Object[] arguments)

		System.String string = System.FormattableString.Invariant(formattableString) //(FormattableString formattable)
		return string
		throw new System.NullReferenceException()

		INSN_184B6EC59:

		INSN_184B6EC79:

		INSN_184B6EC99:

		INSN_184B6ECB9:


