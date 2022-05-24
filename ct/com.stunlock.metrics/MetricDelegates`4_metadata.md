Type: StunMetrics.Metrics.MetricDelegates`4:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: Initialize
		Type: StunMetrics.Collections.RefActionDelegate`4<T,StunMetrics.Metrics.FullMetricId`1<TDef>,StunMetrics.DataId,StunMetrics.Core.MetricPool>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: GetDefinition
		Type: StunMetrics.Collections.RefFuncDelegate`2<T,StunMetrics.Metrics.FullMetricId`1<TDef>>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: Dispose
		Type: StunMetrics.Collections.RefActionDelegate`2<T,StunMetrics.Core.MetricPool>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: CreateSnapshot
		Type: StunMetrics.Collections.RefFuncDelegate`4<T,StunMetrics.Core.MetricPool,StunMetrics.Reporting.MetricSnapshot,TRawSnapshot>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: Reset
		Type: StunMetrics.Collections.RefActionDelegate`2<T,StunMetrics.Core.MetricPool>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: DoInitialize:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037AFC50
		Ram Offset 0x1837b0e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metric
			Type: T
			Default Value: 
		Parameter 1:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<TDef>
			Default Value: 
		Parameter 2:
			Name: metricDataId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 3:
			Name: pool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: DoGetDefinition:
		Accessibility: Private
		Return Type: StunMetrics.Metrics.FullMetricId`1<TDef>
		File Offset 0x00F144B0
		Ram Offset 0x180f156b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metric
			Type: T
			Default Value: 
	Method: DoDispose:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037AFAD0
		Ram Offset 0x1837b0cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metric
			Type: T
			Default Value: 
		Parameter 1:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: DoCreateSnapshot:
		Accessibility: Private
		Return Type: TRawSnapshot
		File Offset 0x037AFA20
		Ram Offset 0x1837b0c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metric
			Type: T
			Default Value: 
		Parameter 1:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 2:
			Name: snapshot
			Type: StunMetrics.Reporting.MetricSnapshot
			Default Value: 
	Method: DoReset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037AFD20
		Ram Offset 0x1837b0f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metric
			Type: T
			Default Value: 
		Parameter 1:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037AFD40
		Ram Offset 0x1837b0f40
		Virtual Method Slot: 65535
