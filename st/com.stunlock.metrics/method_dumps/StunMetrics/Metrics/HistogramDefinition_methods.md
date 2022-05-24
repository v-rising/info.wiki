Type: HistogramDefinition


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.HistogramDefinition
	StunMetrics.Metrics.MetricBaseData StunMetrics.Metrics.MetricDefinition.get_MetricData()
		this.MetricData = constant1
		return this



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.HistogramDefinition
	System.Void .ctor(System.Int32 identifier, StunMetrics.Unit unit, StunMetrics.SamplingType samplingType, System.Boolean reverseValuePriority, StunMetrics.MetricTags tags)
		ulong local6 = 0
		System.Int32 local8 = samplingType.value__
		this.MetricData = identifier
		this.ReverseValuePriority = 0
		this.SamplingType = local8
		return


