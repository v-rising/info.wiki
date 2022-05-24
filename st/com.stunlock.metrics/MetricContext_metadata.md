Type: StunMetrics.MetricContext:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Id
		Type: StunMetrics.ContextId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ContextDefinition
		Type: StunMetrics.ContextDefinition
		Offset in Defining Type: 0x10
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02595900
		Ram Offset 0x182596500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: contextId
			Type: StunMetrics.ContextId
			Default Value: 
		Parameter 1:
			Name: contextDefinition
			Type: StunMetrics.ContextDefinition
			Default Value: 