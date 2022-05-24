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
		File Offset 0x00CF7660
		Ram Offset 0x180cf8860
		Virtual Method Slot: 65535

	Method: set_InternalContext:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F39500
		Ram Offset 0x183f3a700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.MetricContext
			Default Value: 
	Method: get_BaseContext:
		Accessibility: Public
		Return Type: StunMetrics.MetricContext
		File Offset 0x03F39490
		Ram Offset 0x183f3a690
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F39250
		Ram Offset 0x183f3a450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: contextPool
			Type: StunMetrics.Metrics.ContextPool
			Default Value: 
	Method: GetOrAdd:
		Accessibility: Public
		Return Type: StunMetrics.MetricContext
		File Offset 0x03F38E40
		Ram Offset 0x183f3a040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: contextName
			Type: System.String
			Default Value: 
	Method: GetOrAdd:
		Accessibility: Public
		Return Type: StunMetrics.MetricContext
		File Offset 0x03F39030
		Ram Offset 0x183f3a230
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
		File Offset 0x03F391D0
		Ram Offset 0x183f3a3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: contextId
			Type: StunMetrics.ContextId
			Default Value: 