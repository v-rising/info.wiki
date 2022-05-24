Type: StunMetrics.Reporting.MetricSnapshot:
	Base Class: 
		System.Object

	Interfaces:

	Field: _ListSystem
		Type: StunMetrics.Collections.ListSystem`1<StunMetrics.DataId>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _MeterSetItems
		Type: System.Collections.Generic.Dictionary`2<StunMetrics.Collections.ListNodeId,StunMetrics.Reporting.MeterSnapshot/SetItem>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CounterSetItems
		Type: System.Collections.Generic.Dictionary`2<StunMetrics.Collections.ListNodeId,StunMetrics.Reporting.CounterSnapshot/SetItem>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CounterSetItemLists
		Type: System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.MetricId,StunMetrics.Collections.ListNodeId>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <SnapshotId>k__BackingField
		Type: StunMetrics.DataId
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <BaseContextId>k__BackingField
		Type: StunMetrics.ContextId
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: Contexts
		Type: System.Collections.Generic.Dictionary`2<StunMetrics.ContextId,StunMetrics.ContextDefinition>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Gauges
		Type: System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition>,StunMetrics.Reporting.GaugeSnapshot>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Meters
		Type: System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition>,StunMetrics.Reporting.MeterSnapshot>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: Timers
		Type: System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>,StunMetrics.Reporting.TimerSnapshot>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: Counters
		Type: System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition>,StunMetrics.Reporting.CounterSnapshot>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: Histograms
		Type: System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>,StunMetrics.Reporting.HistogramSnapshot>
		Offset in Defining Type: 0x70
		Has Default: False

	Method: get_SnapshotId:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x020A5C60
		Ram Offset 0x1820a6860
		Virtual Method Slot: 65535

	Method: set_SnapshotId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x020A5DE0
		Ram Offset 0x1820a69e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.DataId
			Default Value: 
	Method: set_BaseContextId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02598190
		Ram Offset 0x182598d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.ContextId
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02597BB0
		Ram Offset 0x1825987b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: StunMetrics.MetricConfig
			Default Value: 
	Method: InitializeNewSnapshot:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x025979F0
		Ram Offset 0x1825985f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: snapshotId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: baseContextId
			Type: StunMetrics.ContextId
			Default Value: 
	Method: Clear:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02597850
		Ram Offset 0x182598450
		Virtual Method Slot: 65535

	Method: AddContext:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x025971F0
		Ram Offset 0x182597df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: contextId
			Type: StunMetrics.ContextId
			Default Value: 
		Parameter 1:
			Name: definition
			Type: StunMetrics.ContextDefinition
			Default Value: 
	Method: AddSubMeter:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02597770
		Ram Offset 0x182598370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listStartNode
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: StunMetrics.Reporting.MeterSnapshot/SetItem
			Default Value: 
	Method: AddCounterSetItem:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02597280
		Ram Offset 0x182597e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listStartNode
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: StunMetrics.Reporting.CounterSnapshot/SetItem
			Default Value: 
	Method: AddSnapshot:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x025975D0
		Ram Offset 0x1825981d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition>
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: StunMetrics.Reporting.GaugeSnapshot
			Default Value: 
	Method: AddSnapshot:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x025973F0
		Ram Offset 0x182597ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition>
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: StunMetrics.Reporting.MeterSnapshot
			Default Value: 
	Method: AddSnapshot:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x025974B0
		Ram Offset 0x1825980b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: StunMetrics.Reporting.TimerSnapshot
			Default Value: 
	Method: AddSnapshot:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02597350
		Ram Offset 0x182597f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition>
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: StunMetrics.Reporting.CounterSnapshot
			Default Value: 
	Method: AddSnapshot:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02597660
		Ram Offset 0x182598260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: StunMetrics.Reporting.HistogramSnapshot
			Default Value: 