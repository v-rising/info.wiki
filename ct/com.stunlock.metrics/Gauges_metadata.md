Type: StunMetrics.Metrics.Gauges:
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
	Method: SetValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F3C7B0
		Ram Offset 0x183f3d9b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gaugeId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Double
			Default Value: 
	Method: GetOrAdd:
		Accessibility: Assembly
		Return Type: StunMetrics.DataId
		File Offset 0x03F3C610
		Ram Offset 0x183f3d810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition>
			Default Value: 