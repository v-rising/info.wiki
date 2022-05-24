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
		File Offset 0x025950C0
		Ram Offset 0x182595cc0
		Virtual Method Slot: 65535

	Method: get_MetricId:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition>
		File Offset 0x02595760
		Ram Offset 0x182596360
		Virtual Method Slot: 4

	Method: set_MetricId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02595790
		Ram Offset 0x182596390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition>
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025952D0
		Ram Offset 0x182595ed0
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
		File Offset 0x02595000
		Ram Offset 0x182595c00
		Virtual Method Slot: 7

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: CreateSnapshot:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.MeterSnapshot
		File Offset 0x02594B70
		Ram Offset 0x182595770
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
		File Offset 0x025953A0
		Ram Offset 0x182595fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int64
			Default Value: 
	Method: Mark:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025953C0
		Ram Offset 0x182595fc0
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
		File Offset 0x02595140
		Ram Offset 0x182595d40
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
		File Offset 0x025956A0
		Ram Offset 0x1825962a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02595530
		Ram Offset 0x182596130
		Virtual Method Slot: 8

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 