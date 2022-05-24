Type: StunMetrics.Metrics.MetricId:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<StunMetrics.Metrics.MetricId>

	Nested Types:
		StunMetrics.Metrics.MetricId/DefaultEqualityComparer

	Static Field: EqualityComparer
		Type: System.Collections.Generic.IEqualityComparer`1<StunMetrics.Metrics.MetricId>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ContextId
		Type: StunMetrics.ContextId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MetricIdentifier
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F3F500
		Ram Offset 0x183f40700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: contextId
			Type: StunMetrics.ContextId
			Default Value: 
		Parameter 1:
			Name: metricIdentifier
			Type: System.Int32
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03F3EF90
		Ram Offset 0x183f40190
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03F3F050
		Ram Offset 0x183f40250
		Virtual Method Slot: 4

		Parameter 0:
			Name: id
			Type: StunMetrics.Metrics.MetricId
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03F3F0C0
		Ram Offset 0x183f402c0
		Virtual Method Slot: 2

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03F3F100
		Ram Offset 0x183f40300
		Virtual Method Slot: 3

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F3F4A0
		Ram Offset 0x183f406a0
		Virtual Method Slot: 65535
