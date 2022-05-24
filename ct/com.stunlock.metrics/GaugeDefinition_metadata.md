Type: StunMetrics.Metrics.GaugeDefinition:
	Base Class: 
		System.ValueType

	Interfaces:
		StunMetrics.Metrics.MetricDefinition

	Field: MetricData
		Type: StunMetrics.Metrics.MetricBaseData
		Offset in Defining Type: 0x0
		Has Default: False

	Method: StunMetrics.Metrics.MetricDefinition.get_MetricData:
		Accessibility: Private
		Return Type: StunMetrics.Metrics.MetricBaseData
		File Offset 0x01BCB680
		Ram Offset 0x181bcc880
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F3C4D0
		Ram Offset 0x183f3d6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: unit
			Type: StunMetrics.Unit
			Default Value: 
		Parameter 2:
			Name: tags
			Type: StunMetrics.MetricTags
			Default Value: 