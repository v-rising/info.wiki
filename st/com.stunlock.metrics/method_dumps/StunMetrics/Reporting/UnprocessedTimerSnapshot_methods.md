Type: UnprocessedTimerSnapshot


	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.UnprocessedTimerSnapshot
	System.Void .ctor(StunMetrics.Reporting.MeterSnapshot rate, StunMetrics.Reporting.UnprocessedHistogramSnapshot histogram, System.Int64 activeSessions)
		  = rate.
		this.Rate = constant1
		  = rate.
		this. = 
		this. = constant1
		StunMetrics.Metrics.Reservoirs.ReservoirType _ReservoirType = histogram._ReservoirType
		this.UnprocessedHistogram = constant2
		StunMetrics.Metrics.Histogram/UserValueData _LastUserValue = histogram._LastUserValue
		this.UnprocessedHistogram._ReservoirType = _ReservoirType
		this.UnprocessedHistogram._LastUserValue = _LastUserValue
		this.ActiveSessions = activeSessions
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.UnprocessedTimerSnapshot
	System.Void PostLockProcessAndAddToSnapshot(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition> metricId, StunMetrics.Core.MetricPool dataPool, StunMetrics.Reporting.MetricSnapshot snapshot)
		  = metricId.
		  = metricId.

		StunMetrics.Reporting.TimerSnapshot processedSnapshot = .GetProcessedSnapshot()
		  = processedSnapshot.
		  = processedSnapshot.
		System.Nullable`1<System.Double> percentile999 = processedSnapshot.Histogram.Percentile999
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>,StunMetrics.Reporting.TimerSnapshot> timers = snapshot.Timers
		  = metricId.
		  = metricId.

		timers.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.UnprocessedTimerSnapshot
	StunMetrics.Reporting.TimerSnapshot GetProcessedSnapshot(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition> metricId)


