Type: HistogramSnapshot


	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.HistogramSnapshot
	System.Void .ctor(System.Double lastValue, System.Int64 count, System.Double max, System.Double min, System.Double mean, System.Nullable`1<System.Double> median, System.Nullable`1<System.Double> percentile75, System.Nullable`1<System.Double> percentile95, System.Nullable`1<System.Double> percentile98, System.Nullable`1<System.Double> percentile99, System.Nullable`1<System.Double> percentile999, System.UInt32 sampleSize, System.Double stdDev)
		this.Median = 
		this.Count = count
		this.Percentile75 = 
		this.Percentile95 = 
		this.Percentile98 = 
		this.Percentile99 = 
		this.SampleSize = 0
		this.Percentile999 = 
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.HistogramSnapshot
	StunMetrics.Reporting.HistogramSnapshot Scale(System.Double factor)
		this.LastValue = 
		this.Max = factor
		this.Mean = 
		this.Median.has_value = factor
		this.Percentile75.has_value = 
		this.Percentile95.has_value = factor
		this.Percentile98.has_value = 
		this.Percentile99.has_value = factor
		this.Percentile999.has_value = 

		if ( != 0)
		    ulong local2 = 0

		    ..ctor(null) //(T value)
		else
		    ulong local3 = 0
		endif
        

		if (local3 == 0)
            goto INSN_182594221
        endif
		ulong local4 = 0

		..ctor(null) //(T value)

		INSN_182594221:
		ulong local5 = 0

		if (local5 == 0)
            goto INSN_182594278
        endif
		ulong local6 = 0

		..ctor(null) //(T value)

		INSN_182594278:
		ulong local7 = 0

		if (local7 == 0)
            goto INSN_1825942CF
        endif
		ulong local8 = 0

		..ctor(null) //(T value)

		INSN_1825942CF:
		ulong local9 = 0

		if (local9 == 0)
            goto INSN_182594325
        endif
		ulong local10 = 0

		..ctor(null) //(T value)

		INSN_182594325:
		ulong local11 = 0

		if (local11 == 0)
            goto INSN_18259437A
        endif
		ulong local12 = 0

		..ctor(null) //(T value)

		INSN_18259437A:
		ulong local13 = 0
		this.LastValue = 0
		this.Max = factor
		this.Mean = 0
		this.Median.has_value = 0
		this.Percentile75.has_value = factor
		this.Percentile95.has_value = 0
		this.Percentile98.has_value = factor
		this.Percentile99.has_value = 0
		this.Percentile999.has_value = factor
		return this


