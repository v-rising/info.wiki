Type: MeterDefinition


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MeterDefinition
	StunMetrics.Metrics.MetricBaseData StunMetrics.Metrics.MetricDefinition.get_MetricData()
		this.MetricData = constant1
		return this



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MeterDefinition
	System.Void .ctor(System.Int32 identifier, StunMetrics.Unit unit, StunMetrics.TimeUnit rateUnit, StunMetrics.MetricTags tags)
		ulong local5 = 0
		System.Int32 local7 = rateUnit.value__
		this.MetricData = identifier
		this.RateUnit = local7
		return


