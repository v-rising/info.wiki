Type: StunMetrics.Metrics.Histograms:
	Base Class: 
		System.Object

	Interfaces:

	Field: _Registry
		Type: StunMetrics.Core.MetricRegistry
		Offset in Defining Type: 0x10
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CA6D70
		Ram Offset 0x180ca7f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: registry
			Type: StunMetrics.Core.MetricRegistry
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F3D7A0
		Ram Offset 0x183f3e9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: histogramId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: GetOrAdd:
		Accessibility: Assembly
		Return Type: StunMetrics.DataId
		File Offset 0x03F3D600
		Ram Offset 0x183f3e800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>
			Default Value: 