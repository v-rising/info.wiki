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
		File Offset 0x03F48D50
		Ram Offset 0x183f49f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirPool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F489F0
		Ram Offset 0x183f49bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirPool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F498B0
		Ram Offset 0x183f4aab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reservoirPool
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F49930
		Ram Offset 0x183f4ab30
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
		File Offset 0x03F48C30
		Ram Offset 0x183f49e30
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
		File Offset 0x03F48DD0
		Ram Offset 0x183f49fd0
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
		File Offset 0x03F48A70
		Ram Offset 0x183f49c70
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