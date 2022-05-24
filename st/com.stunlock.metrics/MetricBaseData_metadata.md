Type: StunMetrics.Metrics.MetricBaseData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Identifier
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Unit
		Type: StunMetrics.Unit
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Tags
		Type: StunMetrics.MetricTags
		Offset in Defining Type: 0x10
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025957C0
		Ram Offset 0x1825963c0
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