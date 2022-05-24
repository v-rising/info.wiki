Type: StunMetrics.MetricConfig:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Enabled
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: BaseContextName
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ContextCapacity
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: SnapshotCapacity
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: SnapshotListenerCapacity
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SnapshotInterval
		Type: System.TimeSpan
		Offset in Defining Type: 0x20
		Has Default: False

	Field: GaugeCapacity
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PerformanceCounterCapacity
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: CounterCapacity
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CounterSetItemCapacity
		Type: System.Int32
		Offset in Defining Type: 0x34
		Has Default: False

	Field: MeterCapacity
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MeterSetItemCapacity
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: HistogramCapacity_Uniform
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: HistogramCapacity_Exponential
		Type: System.Int32
		Offset in Defining Type: 0x44
		Has Default: False

	Field: HistogramCapacity_SlidingWindow
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: TimerCapacity_Uniform
		Type: System.Int32
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: TimerCapacity_Exponential
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Field: TimerCapacity_SlidingWindow
		Type: System.Int32
		Offset in Defining Type: 0x54
		Has Default: False

	Field: IndividualReservoirSize
		Type: System.UInt32
		Offset in Defining Type: 0x58
		Has Default: False

	Method: get_TotalMetricCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x025958D0
		Ram Offset 0x1825964d0
		Virtual Method Slot: 65535

	Method: get_TotalTimerCapacity:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x025958F0
		Ram Offset 0x1825964f0
		Virtual Method Slot: 65535

	Method: get_TotalHistogramCapacity:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x025958C0
		Ram Offset 0x1825964c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02595800
		Ram Offset 0x182596400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enabled
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: baseContextName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: snapshotCapacity
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: snapshotListenerCapacity
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: snapshotInterval
			Type: System.TimeSpan
			Default Value: 
		Parameter 5:
			Name: contextCapacity
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: gaugeCapacity
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: performanceCounterCapacity
			Type: System.Int32
			Default Value: 
		Parameter 8:
			Name: counterCapacity
			Type: System.Int32
			Default Value: 
		Parameter 9:
			Name: counterSetItemCapacity
			Type: System.Int32
			Default Value: 
		Parameter 10:
			Name: meterCapacity
			Type: System.Int32
			Default Value: 
		Parameter 11:
			Name: meterSetItemCapacity
			Type: System.Int32
			Default Value: 
		Parameter 12:
			Name: histogramCapacity_Uniform
			Type: System.Int32
			Default Value: 
		Parameter 13:
			Name: histogramCapacity_Exponential
			Type: System.Int32
			Default Value: 
		Parameter 14:
			Name: histogramCapacity_SlidingWindow
			Type: System.Int32
			Default Value: 
		Parameter 15:
			Name: timerCapacity_Uniform
			Type: System.Int32
			Default Value: 
		Parameter 16:
			Name: timerCapacity_Exponential
			Type: System.Int32
			Default Value: 
		Parameter 17:
			Name: timerCapacity_SlidingWindow
			Type: System.Int32
			Default Value: 
		Parameter 18:
			Name: individualReservoirSize
			Type: System.UInt32
			Default Value: 1024