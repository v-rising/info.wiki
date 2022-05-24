Type: StunMetrics.Metrics.Timer:
	Base Class: 
		System.ValueType

	Interfaces:
		StunMetrics.Metrics.IMetric`3<StunMetrics.Metrics.TimerDefinition,StunMetrics.Reporting.UnprocessedTimerSnapshot,StunMetrics.Reporting.TimerSnapshot>

	Nested Types:
		StunMetrics.Metrics.Timer/RefDelegates

	Field: _ActiveTimerSessionsCounter
		Type: System.Int64
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _MeterId
		Type: StunMetrics.DataId
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _HistogramId
		Type: StunMetrics.DataId
		Offset in Defining Type: 0x14
		Has Default: False

	Field: <MetricId>k__BackingField
		Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_MetricId:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>
		File Offset 0x025A22D0
		Ram Offset 0x1825a2ed0
		Virtual Method Slot: 4

	Method: set_MetricId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025A2300
		Ram Offset 0x1825a2f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A17C0
		Ram Offset 0x1825a23c0
		Virtual Method Slot: 5

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>
			Default Value: 
		Parameter 1:
			Name: metricDataId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 2:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A20B0
		Ram Offset 0x1825a2cb0
		Virtual Method Slot: 8

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: CreateSnapshot:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.UnprocessedTimerSnapshot
		File Offset 0x025A1220
		Ram Offset 0x1825a1e20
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
		File Offset 0x025A1510
		Ram Offset 0x1825a2110
		Virtual Method Slot: 7

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: Record:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A1E70
		Ram Offset 0x1825a2a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 1:
			Name: duration
			Type: System.Int64
			Default Value: 
		Parameter 2:
			Name: unit
			Type: StunMetrics.TimeUnit
			Default Value: 
	Method: NewContext:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0259A300
		Ram Offset 0x18259af00
		Virtual Method Slot: 65535

	Method: ContextDisposed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02599F60
		Ram Offset 0x18259ab60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 1:
			Name: duration
			Type: System.Int64
			Default Value: 
		Parameter 2:
			Name: unit
			Type: StunMetrics.TimeUnit
			Default Value: 