Type: StunMetrics.Metrics.Reservoirs.ReservoirPool:
	Base Class: 
		System.Object

	Interfaces:

	Field: _ExponentialReservoirPool
		Type: StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _UniformReservoirPool
		Type: StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructUniformReservoir>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SlidingWindowReservoirPool
		Type: StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _WeightedSampleArrayPool
		Type: StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _UserValueArrayPool
		Type: StunMetrics.Collections.ArrayPool`1<StunMetrics.Metrics.Histogram/UserValueData>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _WeightedSampleArraySnapshotId
		Type: StunMetrics.DataId
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _UserValueArraySnapshotId
		Type: StunMetrics.DataId
		Offset in Defining Type: 0x44
		Has Default: False

	Field: _DataPool
		Type: StunMetrics.Core.MetricPool
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ExponentialRescaleTick
		Type: StunMetrics.Core.TimerQueue`1/TickDelegate<StunMetrics.DataId>
		Offset in Defining Type: 0x58
		Has Default: False

	Method: get_WeightedSampleArrayPool:
		Accessibility: Public
		Return Type: StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample>
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: get_UserValueArrayPool:
		Accessibility: Public
		Return Type: StunMetrics.Collections.ArrayPool`1<StunMetrics.Metrics.Histogram/UserValueData>
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0259DCE0
		Ram Offset 0x18259e8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 1:
			Name: config
			Type: StunMetrics.MetricConfig
			Default Value: 
	Method: New:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.Reservoirs.ReservoirId
		File Offset 0x0259D560
		Ram Offset 0x18259e160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: StunMetrics.Metrics.Reservoirs.ReservoirType
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0259D850
		Ram Offset 0x18259e450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.Metrics.Reservoirs.ReservoirId
			Default Value: 
	Method: DisposeAndReturn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0259CCF0
		Ram Offset 0x18259d8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.Metrics.Reservoirs.ReservoirId
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0259DA90
		Ram Offset 0x18259e690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoir
			Type: StunMetrics.Metrics.Reservoirs.ReservoirId
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: GetSnapshot:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.UnprocessedHistogramSnapshot
		File Offset 0x0259D1B0
		Ram Offset 0x18259ddb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoir
			Type: StunMetrics.Metrics.Reservoirs.ReservoirId
			Default Value: 
		Parameter 1:
			Name: reverseValuePriority
			Type: System.Boolean
			Default Value: 
	Method: EnqueueExponentialRescaleTimer:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x0259CFF0
		Ram Offset 0x18259dbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: rescaleInterval
			Type: System.TimeSpan
			Default Value: 
	Method: ExponentialRescaleTick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0259D0F0
		Ram Offset 0x18259dcf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timerId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: tagData
			Type: StunMetrics.DataId
			Default Value: 