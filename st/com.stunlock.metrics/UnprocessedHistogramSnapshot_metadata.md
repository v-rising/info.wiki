Type: StunMetrics.Reporting.UnprocessedHistogramSnapshot:
	Base Class: 
		System.ValueType

	Interfaces:
		StunMetrics.Reporting.IProcessableSnapshot`2<StunMetrics.Metrics.HistogramDefinition,StunMetrics.Reporting.HistogramSnapshot>

	Field: _IsValid
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _ReservoirPool
		Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _ReservoirType
		Type: StunMetrics.Metrics.Reservoirs.ReservoirType
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _UnprocessedArrayId
		Type: StunMetrics.DataId
		Offset in Defining Type: 0x14
		Has Default: False

	Field: _LastUserValue
		Type: StunMetrics.Metrics.Histogram/UserValueData
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _TotalSampleCount
		Type: System.Int64
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ReverseValuePriority
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A3810
		Ram Offset 0x1825a4410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirPool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
		Parameter 1:
			Name: reservoirType
			Type: StunMetrics.Metrics.Reservoirs.ReservoirType
			Default Value: 
		Parameter 2:
			Name: unprocessedArrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 3:
			Name: lastUserValue
			Type: StunMetrics.Metrics.Histogram/UserValueData
			Default Value: 
		Parameter 4:
			Name: totalSampleCount
			Type: System.Int64
			Default Value: 
		Parameter 5:
			Name: reverseValuePriority
			Type: System.Boolean
			Default Value: 
	Method: PostLockProcessAndAddToSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A3630
		Ram Offset 0x1825a4230
		Virtual Method Slot: 4

		Parameter 0:
			Name: metricKey
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>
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
		Return Type: StunMetrics.Reporting.HistogramSnapshot
		File Offset 0x025A3340
		Ram Offset 0x1825a3f40
		Virtual Method Slot: 65535
