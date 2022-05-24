Type: GaugeSnapshot


	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.GaugeSnapshot
	System.Void .ctor(System.Double value)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.GaugeSnapshot
	System.Void StunMetrics.Reporting.IProcessableSnapshot<StunMetrics.Metrics.GaugeDefinition,StunMetrics.Reporting.GaugeSnapshot>.PostLockProcessAndAddToSnapshot(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition> metricId, StunMetrics.Core.MetricPool dataPool, StunMetrics.Reporting.MetricSnapshot snapshot)
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition>,StunMetrics.Reporting.GaugeSnapshot> gauges = snapshot.Gauges
		  = metricId.

		gauges.Add()
		return
		throw new System.NullReferenceException()


