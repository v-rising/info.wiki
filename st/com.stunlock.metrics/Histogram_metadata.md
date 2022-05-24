Type: StunMetrics.Metrics.Histogram:
	Base Class: 
		System.ValueType

	Interfaces:
		StunMetrics.Metrics.IMetric`3<StunMetrics.Metrics.HistogramDefinition,StunMetrics.Reporting.UnprocessedHistogramSnapshot,StunMetrics.Reporting.HistogramSnapshot>

	Nested Types:
		StunMetrics.Metrics.Histogram/RefDelegates
		StunMetrics.Metrics.Histogram/UserValueData

	Field: _ReservoirId
		Type: StunMetrics.Metrics.Reservoirs.ReservoirId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <MetricId>k__BackingField
		Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_MetricId:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>
		File Offset 0x00BE0D40
		Ram Offset 0x180be1940
		Virtual Method Slot: 4

	Method: set_MetricId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02593F10
		Ram Offset 0x182594b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02593A00
		Ram Offset 0x182594600
		Virtual Method Slot: 5

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>
			Default Value: 
		Parameter 1:
			Name: metricDataId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 2:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: CreateSnapshot:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.UnprocessedHistogramSnapshot
		File Offset 0x02593930
		Ram Offset 0x182594530
		Virtual Method Slot: 6

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: StunMetrics.Reporting.MetricSnapshot
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025939C0
		Ram Offset 0x1825945c0
		Virtual Method Slot: 7

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02593AA0
		Ram Offset 0x1825946a0
		Virtual Method Slot: 8

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02593CE0
		Ram Offset 0x1825948e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirs
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int64
			Default Value: 