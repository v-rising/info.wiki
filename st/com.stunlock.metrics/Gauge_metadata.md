Type: StunMetrics.Metrics.Gauge:
	Base Class: 
		System.ValueType

	Interfaces:
		StunMetrics.Metrics.IMetric`3<StunMetrics.Metrics.GaugeDefinition,StunMetrics.Reporting.GaugeSnapshot,StunMetrics.Reporting.GaugeSnapshot>

	Nested Types:
		StunMetrics.Metrics.Gauge/RefDelegates

	Field: _GaugeValue
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <MetricId>k__BackingField
		Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition>
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_MetricId:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition>
		File Offset 0x02592F30
		Ram Offset 0x182593b30
		Virtual Method Slot: 4

	Method: set_MetricId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02592F00
		Ram Offset 0x182593b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition>
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 7

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01878E90
		Ram Offset 0x181879a90
		Virtual Method Slot: 8

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02592F00
		Ram Offset 0x182593b00
		Virtual Method Slot: 5

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition>
			Default Value: 
		Parameter 1:
			Name: metricDataId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 2:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: SetValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02592EF0
		Ram Offset 0x182593af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 
	Method: CreateSnapshot:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.GaugeSnapshot
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 6

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: StunMetrics.Reporting.MetricSnapshot
			Default Value: 