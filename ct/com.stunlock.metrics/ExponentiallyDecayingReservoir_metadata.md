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
		File Offset 0x03F3A970
		Ram Offset 0x183f3bb70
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
		File Offset 0x03F3A6E0
		Ram Offset 0x183f3b8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirPool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: GetSnapshot:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.UnprocessedHistogramSnapshot
		File Offset 0x03F3A7B0
		Ram Offset 0x183f3b9b0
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
		File Offset 0x03F3BD00
		Ram Offset 0x183f3cf00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: ResetReservoir:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F3BC30
		Ram Offset 0x183f3ce30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F3BE50
		Ram Offset 0x183f3d050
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
		File Offset 0x03F3B710
		Ram Offset 0x183f3c910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: ProcessSnapshot:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.HistogramSnapshot
		File Offset 0x03F3ABB0
		Ram Offset 0x183f3bdb0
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
		File Offset 0x03F3BD90
		Ram Offset 0x183f3cf90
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
		File Offset 0x03F3C2C0
		Ram Offset 0x183f3d4c0
		Virtual Method Slot: 65535
