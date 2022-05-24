Type: StunMetrics.Metrics.Meter:
	Base Class: 
		System.ValueType

	Interfaces:
		StunMetrics.Metrics.IMetric`3<StunMetrics.Metrics.MeterDefinition,StunMetrics.Reporting.MeterSnapshot,StunMetrics.Reporting.MeterSnapshot>

	Nested Types:
		StunMetrics.Metrics.Meter/SetItem
		StunMetrics.Metrics.Meter/ActualMeter
		StunMetrics.Metrics.Meter/RefDelegates

	Field: _SetItemsRootNode
		Type: StunMetrics.Collections.ListNodeId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Wrapper
		Type: StunMetrics.Metrics.Meter/ActualMeter
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _StartTime
		Type: System.Int64
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _MetricDataId
		Type: StunMetrics.DataId
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _TickTimerId
		Type: StunMetrics.DataId
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: <MetricId>k__BackingField
		Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition>
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: GetCurrentNanoSeconds:
		Accessibility: Private
		Return Type: System.Int64
		File Offset 0x03F3E780
		Ram Offset 0x183f3f980
		Virtual Method Slot: 65535

	Method: get_MetricId:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition>
		File Offset 0x037AFAF0
		Ram Offset 0x1837b0cf0
		Virtual Method Slot: 4

	Method: set_MetricId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F3EE20
		Ram Offset 0x183f40020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition>
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F3E990
		Ram Offset 0x183f3fb90
		Virtual Method Slot: 5

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition>
			Default Value: 
		Parameter 1:
			Name: metricDataId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 2:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F3E6C0
		Ram Offset 0x183f3f8c0
		Virtual Method Slot: 7

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: CreateSnapshot:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.MeterSnapshot
		File Offset 0x03F3E230
		Ram Offset 0x183f3f430
		Virtual Method Slot: 6

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: StunMetrics.Reporting.MetricSnapshot
			Default Value: 
	Method: Mark:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F3EA60
		Ram Offset 0x183f3fc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int64
			Default Value: 
	Method: Mark:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F3EA80
		Ram Offset 0x183f3fc80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 1:
			Name: item
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: count
			Type: System.Int64
			Default Value: 
	Method: GetOrAddSubMeter:
		Accessibility: Private
		Return Type: StunMetrics.DataId
		File Offset 0x03F3E800
		Ram Offset 0x183f3fa00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 1:
			Name: definition
			Type: StunMetrics.Metrics.Meter/SetItem/Definition
			Default Value: 
	Method: Tick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F3ED60
		Ram Offset 0x183f3ff60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F3EBF0
		Ram Offset 0x183f3fdf0
		Virtual Method Slot: 8

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 