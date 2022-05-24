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
		File Offset 0x00BDCD60
		Ram Offset 0x180bdd960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: registry
			Type: StunMetrics.Core.MetricRegistry
			Default Value: 
	Method: SetValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025930F0
		Ram Offset 0x182593cf0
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
		File Offset 0x02592F50
		Ram Offset 0x182593b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition>
			Default Value: 