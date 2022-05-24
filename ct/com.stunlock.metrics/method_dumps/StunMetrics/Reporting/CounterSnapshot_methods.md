Type: CounterSnapshot


	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.CounterSnapshot
	System.Void .ctor(System.Int64 count, StunShared.Optional`1<StunMetrics.Collections.ListNodeId> firstSetItemNode)



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.CounterSnapshot
	System.Void StunMetrics.Reporting.IProcessableSnapshot<StunMetrics.Metrics.CounterDefinition,StunMetrics.Reporting.CounterSnapshot>.PostLockProcessAndAddToSnapshot(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition> metricId, StunMetrics.Core.MetricPool dataPool, StunMetrics.Reporting.MetricSnapshot snapshot)
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition>,StunMetrics.Reporting.CounterSnapshot> counters = snapshot.Counters
		  = metricId.

		counters.Add()
		return
		throw new System.NullReferenceException()


