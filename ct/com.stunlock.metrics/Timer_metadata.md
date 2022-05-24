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
		File Offset 0x037AFB20
		Ram Offset 0x1837b0d20
		Virtual Method Slot: 4

	Method: set_MetricId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F4B570
		Ram Offset 0x183f4c770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F4AA60
		Ram Offset 0x183f4bc60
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
		File Offset 0x03F4B350
		Ram Offset 0x183f4c550
		Virtual Method Slot: 8

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: CreateSnapshot:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.UnprocessedTimerSnapshot
		File Offset 0x03F4A4C0
		Ram Offset 0x183f4b6c0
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
		File Offset 0x03F4A7B0
		Ram Offset 0x183f4b9b0
		Virtual Method Slot: 7

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: Record:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F4B110
		Ram Offset 0x183f4c310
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
		File Offset 0x03F43960
		Ram Offset 0x183f44b60
		Virtual Method Slot: 65535

	Method: ContextDisposed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F435C0
		Ram Offset 0x183f447c0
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