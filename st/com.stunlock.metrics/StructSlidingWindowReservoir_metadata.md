Type: StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates

	Field: _Count
		Type: System.Int64
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _ArrayId
		Type: StunMetrics.DataId
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _LastUserValue
		Type: StunMetrics.Metrics.Histogram/UserValueData
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0259FAB0
		Ram Offset 0x1825a06b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirPool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0259F750
		Ram Offset 0x1825a0350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirPool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A0610
		Ram Offset 0x1825a1210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirPool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A0690
		Ram Offset 0x1825a1290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirPool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: GetSnapshot:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.UnprocessedHistogramSnapshot
		File Offset 0x0259F990
		Ram Offset 0x1825a0590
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
	Method: ProcessSnapshot:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.HistogramSnapshot
		File Offset 0x0259FB30
		Ram Offset 0x1825a0730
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
	Method: GetPercentileValue:
		Accessibility: Private
		Return Type: System.Double
		File Offset 0x0259F7D0
		Ram Offset 0x1825a03d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirPool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
		Parameter 1:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 2:
			Name: percentile
			Type: System.Double
			Default Value: 
		Parameter 3:
			Name: sampleSize
			Type: System.UInt32
			Default Value: 