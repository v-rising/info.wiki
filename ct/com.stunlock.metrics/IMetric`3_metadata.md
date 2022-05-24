Type: StunMetrics.Metrics.IMetric`3:
	Base Class: 
		

	Interfaces:

	Method: get_MetricId:
		Accessibility: Public
		Return Type: StunMetrics.Metrics.FullMetricId`1<TDef>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 0

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 1

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<TDef>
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
		Return Type: TRawSnapshot
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 2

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
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 3

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 