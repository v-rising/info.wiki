Type: StunMetrics.Reporting.MeterSnapshot:
	Base Class: 
		System.ValueType

	Interfaces:
		StunMetrics.Reporting.IProcessableSnapshot`2<StunMetrics.Metrics.MeterDefinition,StunMetrics.Reporting.MeterSnapshot>

	Nested Types:
		StunMetrics.Reporting.MeterSnapshot/SetItem
		StunMetrics.Reporting.MeterSnapshot/Data

	Field: MeterData
		Type: StunMetrics.Reporting.MeterSnapshot/Data
		Offset in Defining Type: 0x0
		Has Default: False

	Field: FirstSetItemNode
		Type: StunShared.Optional`1<StunMetrics.Collections.ListNodeId>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F3E200
		Ram Offset 0x183f3f400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: meterData
			Type: StunMetrics.Reporting.MeterSnapshot/Data
			Default Value: 
		Parameter 1:
			Name: firstSetItemNode
			Type: StunShared.Optional`1<StunMetrics.Collections.ListNodeId>
			Default Value: 
	Method: StunMetrics.Reporting.IProcessableSnapshot<StunMetrics.Metrics.MeterDefinition,StunMetrics.Reporting.MeterSnapshot>.PostLockProcessAndAddToSnapshot:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F3E110
		Ram Offset 0x183f3f310
		Virtual Method Slot: 4

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition>
			Default Value: 
		Parameter 1:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 2:
			Name: snapshot
			Type: StunMetrics.Reporting.MetricSnapshot
			Default Value: 