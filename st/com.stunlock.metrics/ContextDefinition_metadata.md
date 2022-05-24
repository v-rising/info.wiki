Type: StunMetrics.ContextDefinition:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<StunMetrics.ContextDefinition>

	Field: ParentContextId
		Type: StunShared.Optional`1<StunMetrics.ContextId>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ContextName
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0258EEE0
		Ram Offset 0x18258fae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: contextName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: parentContextId
			Type: StunShared.Optional`1<StunMetrics.ContextId>
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258E9E0
		Ram Offset 0x18258f5e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: StunMetrics.ContextDefinition
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0258EB10
		Ram Offset 0x18258f710
		Virtual Method Slot: 2

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0258EBE0
		Ram Offset 0x18258f7e0
		Virtual Method Slot: 3
