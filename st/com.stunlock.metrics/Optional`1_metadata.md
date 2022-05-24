Type: StunShared.Optional`1:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: hasValue
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: value
		Type: T
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_HasValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00704650
		Ram Offset 0x180705250
		Virtual Method Slot: 65535

	Method: get_Value:
		Accessibility: Public
		Return Type: T
		File Offset 0x04E4BAE0
		Ram Offset 0x184e4c6e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04E4B920
		Ram Offset 0x184e4c520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: Empty:
		Accessibility: Public
		Return Type: StunShared.Optional`1<T>
		File Offset 0x00E9E470
		Ram Offset 0x180e9f070
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: StunShared.Optional`1<T>
		File Offset 0x04E4B0B0
		Ram Offset 0x184e4bcb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: StunShared.Optional`1<T>
		File Offset 0x04E4BD00
		Ram Offset 0x184e4c900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04E4B500
		Ram Offset 0x184e4c100
		Virtual Method Slot: 3
