Type: StunMetrics.Reporting.UnprocessedTimerSnapshot:
	Base Class: 
		System.ValueType

	Interfaces:
		StunMetrics.Reporting.IProcessableSnapshot`2<StunMetrics.Metrics.TimerDefinition,StunMetrics.Reporting.TimerSnapshot>

	Field: Rate
		Type: StunMetrics.Reporting.MeterSnapshot
		Offset in Defining Type: 0x0
		Has Default: False

	Field: UnprocessedHistogram
		Type: StunMetrics.Reporting.UnprocessedHistogramSnapshot
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ActiveSessions
		Type: System.Int64
		Offset in Defining Type: 0x70
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A3C40
		Ram Offset 0x1825a4840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rate
			Type: StunMetrics.Reporting.MeterSnapshot
			Default Value: 
		Parameter 1:
			Name: histogram
			Type: StunMetrics.Reporting.UnprocessedHistogramSnapshot
			Default Value: 
		Parameter 2:
			Name: activeSessions
			Type: System.Int64
			Default Value: 
	Method: PostLockProcessAndAddToSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A3A60
		Ram Offset 0x1825a4660
		Virtual Method Slot: 4

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>
			Default Value: 
		Parameter 1:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 2:
			Name: snapshot
			Type: StunMetrics.Reporting.MetricSnapshot
			Default Value: 
	Method: GetProcessedSnapshot:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.TimerSnapshot
		File Offset 0x025A3880
		Ram Offset 0x1825a4480
		Virtual Method Slot: 5

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>
			Default Value: 