Type: TimerSnapshot


	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.TimerSnapshot
	System.Void .ctor(StunMetrics.Reporting.MeterSnapshot rate, StunMetrics.Reporting.HistogramSnapshot histogram, System.Int64 activeSessions)
		this.ActiveSessions = activeSessions
		  = rate.
		  = rate.
		this.Histogram = constant2
		System.Double mean = histogram.Mean
		this.Rate = constant1
		System.Double double = histogram.Max
		this. = 
		this.Histogram.Max = double
		System.Boolean has_value = histogram.Median.has_value
		this.Histogram.Mean = mean
		System.Boolean has_value2 = histogram.Percentile75.has_value
		this.Histogram.Median.has_value = has_value
		System.Boolean has_value3 = histogram.Percentile95.has_value
		this.Histogram.Percentile75.has_value = has_value2
		System.Boolean has_value4 = histogram.Percentile98.has_value
		this.Histogram.Percentile95.has_value = has_value3
		System.Boolean has_value5 = histogram.Percentile99.has_value
		this.Histogram.Percentile98.has_value = has_value4
		System.Boolean has_value6 = histogram.Percentile999.has_value
		this.Histogram.Percentile99.has_value = has_value5
		this.Histogram.Percentile999.has_value = has_value6
		return


