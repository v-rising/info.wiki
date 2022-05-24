Type: StunMetrics.Metrics.Counter:
	Base Class: 
		System.ValueType

	Interfaces:
		StunMetrics.Metrics.IMetric`3<StunMetrics.Metrics.CounterDefinition,StunMetrics.Reporting.CounterSnapshot,StunMetrics.Reporting.CounterSnapshot>

	Nested Types:
		StunMetrics.Metrics.Counter/SetItem

	Field: _SetItemsRootNode
		Type: StunMetrics.Collections.ListNodeId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Counter
		Type: System.Int64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: <MetricId>k__BackingField
		Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_MetricId:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition>
		File Offset 0x00F144B0
		Ram Offset 0x180f156b0
		Virtual Method Slot: 4

	Method: set_MetricId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F399E0
		Ram Offset 0x183f3abe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition>
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F39A10
		Ram Offset 0x183f3ac10
		Virtual Method Slot: 8

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F399E0
		Ram Offset 0x183f3abe0
		Virtual Method Slot: 5

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition>
			Default Value: 
		Parameter 1:
			Name: metricDataId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 2:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: CreateSnapshot:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.CounterSnapshot
		File Offset 0x03F39610
		Ram Offset 0x183f3a810
		Virtual Method Slot: 6

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: StunMetrics.Reporting.MetricSnapshot
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F39980
		Ram Offset 0x183f3ab80
		Virtual Method Slot: 7

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 