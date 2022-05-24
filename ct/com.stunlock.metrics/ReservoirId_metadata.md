Type: StunMetrics.Metrics.Reservoirs.ReservoirId:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Id
		Type: StunMetrics.DataId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Type
		Type: StunMetrics.Metrics.Reservoirs.ReservoirType
		Offset in Defining Type: 0xC
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F3F500
		Ram Offset 0x183f40700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: type
			Type: StunMetrics.Metrics.Reservoirs.ReservoirType
			Default Value: 