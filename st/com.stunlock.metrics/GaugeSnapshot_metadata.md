Type: StunMetrics.Reporting.GaugeSnapshot:
	Base Class: 
		System.ValueType

	Interfaces:
		StunMetrics.Reporting.IProcessableSnapshot`2<StunMetrics.Metrics.GaugeDefinition,StunMetrics.Reporting.GaugeSnapshot>

	Field: Value
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02592EF0
		Ram Offset 0x182593af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 
	Method: StunMetrics.Reporting.IProcessableSnapshot<StunMetrics.Metrics.GaugeDefinition,StunMetrics.Reporting.GaugeSnapshot>.PostLockProcessAndAddToSnapshot:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02592E60
		Ram Offset 0x182593a60
		Virtual Method Slot: 4

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition>
			Default Value: 
		Parameter 1:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 2:
			Name: snapshot
			Type: StunMetrics.Reporting.MetricSnapshot
			Default Value: 