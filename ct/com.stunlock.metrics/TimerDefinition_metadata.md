Type: StunMetrics.Metrics.TimerDefinition:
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

	Field: DurationUnit
		Type: StunMetrics.TimeUnit
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ReverseValuePriority
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SamplingType
		Type: StunMetrics.SamplingType
		Offset in Defining Type: 0x24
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
		File Offset 0x03F4A390
		Ram Offset 0x183f4b590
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
			Name: durationUnit
			Type: StunMetrics.TimeUnit
			Default Value: 
		Parameter 4:
			Name: samplingType
			Type: StunMetrics.SamplingType
			Default Value: 
		Parameter 5:
			Name: reverseValuePriority
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: tags
			Type: StunMetrics.MetricTags
			Default Value: 