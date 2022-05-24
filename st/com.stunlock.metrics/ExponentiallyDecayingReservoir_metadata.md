Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample
		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/RefDelegates
		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/SamplePriorityComparer
		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSampleValueComparer

	Field: _ValuesByPriority
		Type: StunMetrics.DataId
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: RescaleInterval
		Type: System.TimeSpan
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Lock
		Type: StunShared.SpinLock
		Offset in Defining Type: 0xC
		Has Default: False

	Field: _Count
		Type: System.Int64
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _StartTime
		Type: System.Int64
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _LastUserValue
		Type: StunMetrics.Metrics.Histogram/UserValueData
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ReservoirId
		Type: StunMetrics.DataId
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _TimerId
		Type: StunMetrics.DataId
		Offset in Defining Type: 0x34
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02591290
		Ram Offset 0x182591e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: reservoirPool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02591000
		Ram Offset 0x182591c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirPool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: GetSnapshot:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.UnprocessedHistogramSnapshot
		File Offset 0x025910D0
		Ram Offset 0x182591cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirPool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
		Parameter 1:
			Name: snapshotArrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 2:
			Name: reverseValuePriority
			Type: System.Boolean
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02592620
		Ram Offset 0x182593220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: ResetReservoir:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02592550
		Ram Offset 0x182593150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02592770
		Ram Offset 0x182593370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirPool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: Rescale:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02592030
		Ram Offset 0x182592c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: ProcessSnapshot:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.HistogramSnapshot
		File Offset 0x025914D0
		Ram Offset 0x1825920d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirs
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
		Parameter 1:
			Name: lastUserValue
			Type: StunMetrics.Metrics.Histogram/UserValueData
			Default Value: 
		Parameter 2:
			Name: snapshotArrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 3:
			Name: count
			Type: System.Int64
			Default Value: 
		Parameter 4:
			Name: reverseValuePriority
			Type: System.Boolean
			Default Value: 
	Method: TryFindPercentile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025926B0
		Ram Offset 0x1825932b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetQuantile
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: quantile
			Type: System.Double
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Double
			Default Value: 
		Parameter 3:
			Name: prevValue
			Type: System.Double
			Default Value: 
		Parameter 4:
			Name: percentile
			Type: System.Nullable`1<System.Double>
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02592BE0
		Ram Offset 0x1825937e0
		Virtual Method Slot: 65535
