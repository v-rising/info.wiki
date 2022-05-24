Type: StunMetrics.Metrics.MeterDefinition:
	Base Class: 
		System.ValueType

	Interfaces:
		StunMetrics.Metrics.MetricDefinition

	Field: MetricData
		Type: StunMetrics.Metrics.MetricBaseData
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RateUnit
		Type: StunMetrics.TimeUnit
		Offset in Defining Type: 0x18
		Has Default: False

	Method: StunMetrics.Metrics.MetricDefinition.get_MetricData:
		Accessibility: Private
		Return Type: StunMetrics.Metrics.MetricBaseData
		File Offset 0x01E93670
		Ram Offset 0x181e94270
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02594550
		Ram Offset 0x182595150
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
			Name: rateUnit
			Type: StunMetrics.TimeUnit
			Default Value: 
		Parameter 3:
			Name: tags
			Type: StunMetrics.MetricTags
			Default Value: 