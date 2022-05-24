Type: StunMetrics.Reporting.CounterSnapshot:
	Base Class: 
		System.ValueType

	Interfaces:
		StunMetrics.Reporting.IProcessableSnapshot`2<StunMetrics.Metrics.CounterDefinition,StunMetrics.Reporting.CounterSnapshot>

	Nested Types:
		StunMetrics.Reporting.CounterSnapshot/SetItem

	Field: Count
		Type: System.Int64
		Offset in Defining Type: 0x0
		Has Default: False

	Field: FirstSetItemNode
		Type: StunShared.Optional`1<StunMetrics.Collections.ListNodeId>
		Offset in Defining Type: 0x8
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0258FEF0
		Ram Offset 0x182590af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int64
			Default Value: 
		Parameter 1:
			Name: firstSetItemNode
			Type: StunShared.Optional`1<StunMetrics.Collections.ListNodeId>
			Default Value: 
	Method: StunMetrics.Reporting.IProcessableSnapshot<StunMetrics.Metrics.CounterDefinition,StunMetrics.Reporting.CounterSnapshot>.PostLockProcessAndAddToSnapshot:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0258FE30
		Ram Offset 0x182590a30
		Virtual Method Slot: 4

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition>
			Default Value: 
		Parameter 1:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 2:
			Name: snapshot
			Type: StunMetrics.Reporting.MetricSnapshot
			Default Value: 