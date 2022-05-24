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
		File Offset 0x00C71E50
		Ram Offset 0x180c73050
		Virtual Method Slot: 65535

	Method: set_Gauges:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C829F0
		Ram Offset 0x180c83bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Gauge, StunMetrics.Metrics.GaugeDefinition, StunMetrics.Reporting.GaugeSnapshot, StunMetrics.Reporting.GaugeSnapshot>
			Default Value: 
	Method: get_Meters:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Meter, StunMetrics.Metrics.MeterDefinition, StunMetrics.Reporting.MeterSnapshot, StunMetrics.Reporting.MeterSnapshot>
		File Offset 0x00C71E60
		Ram Offset 0x180c73060
		Virtual Method Slot: 65535

	Method: set_Meters:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81A90
		Ram Offset 0x180c82c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Meter, StunMetrics.Metrics.MeterDefinition, StunMetrics.Reporting.MeterSnapshot, StunMetrics.Reporting.MeterSnapshot>
			Default Value: 
	Method: get_Timers:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Timer, StunMetrics.Metrics.TimerDefinition, StunMetrics.Reporting.UnprocessedTimerSnapshot, StunMetrics.Reporting.TimerSnapshot>
		File Offset 0x00C829A0
		Ram Offset 0x180c83ba0
		Virtual Method Slot: 65535

	Method: set_Timers:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C829E0
		Ram Offset 0x180c83be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Timer, StunMetrics.Metrics.TimerDefinition, StunMetrics.Reporting.UnprocessedTimerSnapshot, StunMetrics.Reporting.TimerSnapshot>
			Default Value: 
	Method: get_Histograms:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Histogram, StunMetrics.Metrics.HistogramDefinition, StunMetrics.Reporting.UnprocessedHistogramSnapshot, StunMetrics.Reporting.HistogramSnapshot>
		File Offset 0x00C82570
		Ram Offset 0x180c83770
		Virtual Method Slot: 65535

	Method: set_Histograms:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C82DE0
		Ram Offset 0x180c83fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Histogram, StunMetrics.Metrics.HistogramDefinition, StunMetrics.Reporting.UnprocessedHistogramSnapshot, StunMetrics.Reporting.HistogramSnapshot>
			Default Value: 
	Method: get_Counters:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Counter, StunMetrics.Metrics.CounterDefinition, StunMetrics.Reporting.CounterSnapshot, StunMetrics.Reporting.CounterSnapshot>
		File Offset 0x00C82C00
		Ram Offset 0x180c83e00
		Virtual Method Slot: 65535

	Method: set_Counters:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C82B20
		Ram Offset 0x180c83d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Counter, StunMetrics.Metrics.CounterDefinition, StunMetrics.Reporting.CounterSnapshot, StunMetrics.Reporting.CounterSnapshot>
			Default Value: 
	Method: get_ListSystem:
		Accessibility: Public
		Return Type: StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId>
		File Offset 0x00C71EE0
		Ram Offset 0x180c730e0
		Virtual Method Slot: 65535

	Method: set_ListSystem:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C864B0
		Ram Offset 0x180c876b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId>
			Default Value: 
	Method: get_MeterSetItemPool:
		Accessibility: Public
		Return Type: StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Meter/SetItem/Definition, StunMetrics.Metrics.Meter/SetItem>
		File Offset 0x00C87A30
		Ram Offset 0x180c88c30
		Virtual Method Slot: 65535

	Method: set_MeterSetItemPool:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C85D10
		Ram Offset 0x180c86f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Meter/SetItem/Definition, StunMetrics.Metrics.Meter/SetItem>
			Default Value: 
	Method: get_CounterSetItemPool:
		Accessibility: Public
		Return Type: StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Counter/SetItem/Definition, StunMetrics.Metrics.Counter/SetItem>
		File Offset 0x00C71EF0
		Ram Offset 0x180c730f0
		Virtual Method Slot: 65535

	Method: set_CounterSetItemPool:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C863F0
		Ram Offset 0x180c875f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Counter/SetItem/Definition, StunMetrics.Metrics.Counter/SetItem>
			Default Value: 
	Method: get_Reservoirs:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
		File Offset 0x00C862D0
		Ram Offset 0x180c874d0
		Virtual Method Slot: 65535

	Method: set_Reservoirs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C85D30
		Ram Offset 0x180c86f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
			Default Value: 
	Method: get_TimerQueue:
		Accessibility: Public
		Return Type: StunMetrics.Core.TimerQueue`1<StunMetrics.DataId>
		File Offset 0x00C87A20
		Ram Offset 0x180c88c20
		Virtual Method Slot: 65535

	Method: set_TimerQueue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C87760
		Ram Offset 0x180c88960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Core.TimerQueue`1<StunMetrics.DataId>
			Default Value: 
	Method: get_Reporting:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.ReportingPool
		File Offset 0x00C87940
		Ram Offset 0x180c88b40
		Virtual Method Slot: 65535

	Method: set_Reporting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C87740
		Ram Offset 0x180c88940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Reporting.ReportingPool
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F3F960
		Ram Offset 0x183f40b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: StunMetrics.MetricConfig
			Default Value: 
	Method: Destroy:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03F3F520
		Ram Offset 0x183f40720
		Virtual Method Slot: 65535

	Method: RegisterMeterTickTimer:
		Accessibility: Assembly
		Return Type: StunMetrics.DataId
		File Offset 0x03F3F6F0
		Ram Offset 0x183f408f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: meterId
			Type: StunMetrics.DataId
			Default Value: 
	Method: UnregisterMeterTickTimer:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03F3F8F0
		Ram Offset 0x183f40af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timerId
			Type: StunMetrics.DataId
			Default Value: 
	Method: DoMeterTick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F3F570
		Ram Offset 0x183f40770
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
		File Offset 0x03F3F650
		Ram Offset 0x183f40850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: UnhashName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03F3F7F0
		Ram Offset 0x183f409f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.Int32
			Default Value: 