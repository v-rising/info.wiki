Type: StunMetrics.Core.MetricPool:
	Base Class: 
		System.Object

	Interfaces:

	Field: Config
		Type: StunMetrics.MetricConfig
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <Gauges>k__BackingField
		Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Gauge,StunMetrics.Metrics.GaugeDefinition,StunMetrics.Reporting.GaugeSnapshot,StunMetrics.Reporting.GaugeSnapshot>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <Meters>k__BackingField
		Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Meter,StunMetrics.Metrics.MeterDefinition,StunMetrics.Reporting.MeterSnapshot,StunMetrics.Reporting.MeterSnapshot>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <Timers>k__BackingField
		Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Timer,StunMetrics.Metrics.TimerDefinition,StunMetrics.Reporting.UnprocessedTimerSnapshot,StunMetrics.Reporting.TimerSnapshot>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <Histograms>k__BackingField
		Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Histogram,StunMetrics.Metrics.HistogramDefinition,StunMetrics.Reporting.UnprocessedHistogramSnapshot,StunMetrics.Reporting.HistogramSnapshot>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <Counters>k__BackingField
		Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Counter,StunMetrics.Metrics.CounterDefinition,StunMetrics.Reporting.CounterSnapshot,StunMetrics.Reporting.CounterSnapshot>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _NameHashSystem
		Type: StunShared.StringHashSystem
		Offset in Defining Type: 0x98
		Has Default: False

	Field: ContextPool
		Type: StunMetrics.Metrics.ContextPool
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <ListSystem>k__BackingField
		Type: StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <MeterSetItemPool>k__BackingField
		Type: StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Meter/SetItem/Definition,StunMetrics.Metrics.Meter/SetItem>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <CounterSetItemPool>k__BackingField
		Type: StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Counter/SetItem/Definition,StunMetrics.Metrics.Counter/SetItem>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <Reservoirs>k__BackingField
		Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <TimerQueue>k__BackingField
		Type: StunMetrics.Core.TimerQueue`1<StunMetrics.DataId>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <Reporting>k__BackingField
		Type: StunMetrics.Reporting.ReportingPool
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _MeterTickInterval
		Type: System.TimeSpan
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: MeterTick
		Type: StunMetrics.Core.TimerQueue`1/TickDelegate<StunMetrics.DataId>
		Offset in Defining Type: 0xE0
		Has Default: False

	Method: get_Gauges:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Gauge, StunMetrics.Metrics.GaugeDefinition, StunMetrics.Reporting.GaugeSnapshot, StunMetrics.Reporting.GaugeSnapshot>
		File Offset 0x007E8010
		Ram Offset 0x1807e8c10
		Virtual Method Slot: 65535

	Method: set_Gauges:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014E88B0
		Ram Offset 0x1814e94b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Gauge, StunMetrics.Metrics.GaugeDefinition, StunMetrics.Reporting.GaugeSnapshot, StunMetrics.Reporting.GaugeSnapshot>
			Default Value: 
	Method: get_Meters:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Meter, StunMetrics.Metrics.MeterDefinition, StunMetrics.Reporting.MeterSnapshot, StunMetrics.Reporting.MeterSnapshot>
		File Offset 0x007E8060
		Ram Offset 0x1807e8c60
		Virtual Method Slot: 65535

	Method: set_Meters:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C41CC0
		Ram Offset 0x180c428c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Meter, StunMetrics.Metrics.MeterDefinition, StunMetrics.Reporting.MeterSnapshot, StunMetrics.Reporting.MeterSnapshot>
			Default Value: 
	Method: get_Timers:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Timer, StunMetrics.Metrics.TimerDefinition, StunMetrics.Reporting.UnprocessedTimerSnapshot, StunMetrics.Reporting.TimerSnapshot>
		File Offset 0x007E7FA0
		Ram Offset 0x1807e8ba0
		Virtual Method Slot: 65535

	Method: set_Timers:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011232B0
		Ram Offset 0x181123eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Timer, StunMetrics.Metrics.TimerDefinition, StunMetrics.Reporting.UnprocessedTimerSnapshot, StunMetrics.Reporting.TimerSnapshot>
			Default Value: 
	Method: get_Histograms:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Histogram, StunMetrics.Metrics.HistogramDefinition, StunMetrics.Reporting.UnprocessedHistogramSnapshot, StunMetrics.Reporting.HistogramSnapshot>
		File Offset 0x005DC520
		Ram Offset 0x1805dd120
		Virtual Method Slot: 65535

	Method: set_Histograms:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED6CC0
		Ram Offset 0x180ed78c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Histogram, StunMetrics.Metrics.HistogramDefinition, StunMetrics.Reporting.UnprocessedHistogramSnapshot, StunMetrics.Reporting.HistogramSnapshot>
			Default Value: 
	Method: get_Counters:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Counter, StunMetrics.Metrics.CounterDefinition, StunMetrics.Reporting.CounterSnapshot, StunMetrics.Reporting.CounterSnapshot>
		File Offset 0x00ED6CB0
		Ram Offset 0x180ed78b0
		Virtual Method Slot: 65535

	Method: set_Counters:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CCF5C0
		Ram Offset 0x180cd01c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Counter, StunMetrics.Metrics.CounterDefinition, StunMetrics.Reporting.CounterSnapshot, StunMetrics.Reporting.CounterSnapshot>
			Default Value: 
	Method: get_ListSystem:
		Accessibility: Public
		Return Type: StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId>
		File Offset 0x006138F0
		Ram Offset 0x1806144f0
		Virtual Method Slot: 65535

	Method: set_ListSystem:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DA5450
		Ram Offset 0x180da6050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId>
			Default Value: 
	Method: get_MeterSetItemPool:
		Accessibility: Public
		Return Type: StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Meter/SetItem/Definition, StunMetrics.Metrics.Meter/SetItem>
		File Offset 0x00CD07C0
		Ram Offset 0x180cd13c0
		Virtual Method Slot: 65535

	Method: set_MeterSetItemPool:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018BB2D0
		Ram Offset 0x1818bbed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Meter/SetItem/Definition, StunMetrics.Metrics.Meter/SetItem>
			Default Value: 
	Method: get_CounterSetItemPool:
		Accessibility: Public
		Return Type: StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Counter/SetItem/Definition, StunMetrics.Metrics.Counter/SetItem>
		File Offset 0x00CD07D0
		Ram Offset 0x180cd13d0
		Virtual Method Slot: 65535

	Method: set_CounterSetItemPool:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018BB2C0
		Ram Offset 0x1818bbec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Counter/SetItem/Definition, StunMetrics.Metrics.Counter/SetItem>
			Default Value: 
	Method: get_Reservoirs:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
		File Offset 0x00CD07B0
		Ram Offset 0x180cd13b0
		Virtual Method Slot: 65535

	Method: set_Reservoirs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018BB2E0
		Ram Offset 0x1818bbee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: get_TimerQueue:
		Accessibility: Public
		Return Type: StunMetrics.Core.TimerQueue`1<StunMetrics.DataId>
		File Offset 0x01531650
		Ram Offset 0x181532250
		Virtual Method Slot: 65535

	Method: set_TimerQueue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019F3FC0
		Ram Offset 0x1819f4bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Core.TimerQueue`1<StunMetrics.DataId>
			Default Value: 
	Method: get_Reporting:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.ReportingPool
		File Offset 0x00824EE0
		Ram Offset 0x180825ae0
		Virtual Method Slot: 65535

	Method: set_Reporting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D824B0
		Ram Offset 0x180d830b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Reporting.ReportingPool
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02596300
		Ram Offset 0x182596f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: StunMetrics.MetricConfig
			Default Value: 
	Method: Destroy:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02595EC0
		Ram Offset 0x182596ac0
		Virtual Method Slot: 65535

	Method: RegisterMeterTickTimer:
		Accessibility: Assembly
		Return Type: StunMetrics.DataId
		File Offset 0x02596090
		Ram Offset 0x182596c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: meterId
			Type: StunMetrics.DataId
			Default Value: 
	Method: UnregisterMeterTickTimer:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02596290
		Ram Offset 0x182596e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timerId
			Type: StunMetrics.DataId
			Default Value: 
	Method: DoMeterTick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02595F10
		Ram Offset 0x182596b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timerId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: meterId
			Type: StunMetrics.DataId
			Default Value: 
	Method: HashName:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02595FF0
		Ram Offset 0x182596bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: UnhashName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02596190
		Ram Offset 0x182596d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.Int32
			Default Value: 