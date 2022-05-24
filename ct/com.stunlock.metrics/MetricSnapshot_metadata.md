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
		File Offset 0x03C6E340
		Ram Offset 0x183c6f540
		Virtual Method Slot: 65535

	Method: set_SnapshotId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03C6E490
		Ram Offset 0x183c6f690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.DataId
			Default Value: 
	Method: set_BaseContextId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F417F0
		Ram Offset 0x183f429f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.ContextId
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F41210
		Ram Offset 0x183f42410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: StunMetrics.MetricConfig
			Default Value: 
	Method: InitializeNewSnapshot:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03F41050
		Ram Offset 0x183f42250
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
		File Offset 0x03F40EB0
		Ram Offset 0x183f420b0
		Virtual Method Slot: 65535

	Method: AddContext:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03F40850
		Ram Offset 0x183f41a50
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
		File Offset 0x03F40DD0
		Ram Offset 0x183f41fd0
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
		File Offset 0x03F408E0
		Ram Offset 0x183f41ae0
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
		File Offset 0x03F40C30
		Ram Offset 0x183f41e30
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
		File Offset 0x03F40A50
		Ram Offset 0x183f41c50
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
		File Offset 0x03F40B10
		Ram Offset 0x183f41d10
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
		File Offset 0x03F409B0
		Ram Offset 0x183f41bb0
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
		File Offset 0x03F40CC0
		Ram Offset 0x183f41ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: StunMetrics.Reporting.HistogramSnapshot
			Default Value: 