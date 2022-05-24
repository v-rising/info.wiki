Type: TimerDefinition


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.TimerDefinition
	StunMetrics.Metrics.MetricBaseData StunMetrics.Metrics.MetricDefinition.get_MetricData()
		this.MetricData = constant1
		return this



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.TimerDefinition
	System.Void .ctor(System.Int32 identifier, StunMetrics.Unit unit, StunMetrics.TimeUnit rateUnit, StunMetrics.TimeUnit durationUnit, StunMetrics.SamplingType samplingType, System.Boolean reverseValuePriority, StunMetrics.MetricTags tags)
		ulong local8 = 0
		System.Int32 local10 = rateUnit.value__
		this.MetricData = identifier
		this.DurationUnit = 0
		this.ReverseValuePriority = 0
		this.RateUnit = local10
		this.SamplingType = 0
		return


