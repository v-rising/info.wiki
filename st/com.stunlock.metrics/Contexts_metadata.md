Type: StunMetrics.Metrics.Contexts:
	Base Class: 
		System.Object

	Interfaces:

	Field: _ContextPool
		Type: StunMetrics.Metrics.ContextPool
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <InternalContext>k__BackingField
		Type: StunMetrics.MetricContext
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_Enabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01CEEC50
		Ram Offset 0x181cef850
		Virtual Method Slot: 65535

	Method: set_InternalContext:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0258FE00
		Ram Offset 0x182590a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.MetricContext
			Default Value: 
	Method: get_BaseContext:
		Accessibility: Public
		Return Type: StunMetrics.MetricContext
		File Offset 0x0258FD90
		Ram Offset 0x182590990
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0258FB50
		Ram Offset 0x182590750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: contextPool
			Type: StunMetrics.Metrics.ContextPool
			Default Value: 
	Method: GetOrAdd:
		Accessibility: Public
		Return Type: StunMetrics.MetricContext
		File Offset 0x0258F740
		Ram Offset 0x182590340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: contextName
			Type: System.String
			Default Value: 
	Method: GetOrAdd:
		Accessibility: Public
		Return Type: StunMetrics.MetricContext
		File Offset 0x0258F930
		Ram Offset 0x182590530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: contextName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: parentContextId
			Type: StunMetrics.ContextId
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258FAD0
		Ram Offset 0x1825906d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: contextId
			Type: StunMetrics.ContextId
			Default Value: 