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
		File Offset 0x00E13FD0
		Ram Offset 0x180e151d0
		Virtual Method Slot: 65535

	Method: get_Value:
		Accessibility: Public
		Return Type: T
		File Offset 0x0352CEE0
		Ram Offset 0x18352e0e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0352CD20
		Ram Offset 0x18352df20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: Empty:
		Accessibility: Public
		Return Type: StunShared.Optional`1<T>
		File Offset 0x028AC990
		Ram Offset 0x1828adb90
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: StunShared.Optional`1<T>
		File Offset 0x0352C4B0
		Ram Offset 0x18352d6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: StunShared.Optional`1<T>
		File Offset 0x0352D100
		Ram Offset 0x18352e300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0352C900
		Ram Offset 0x18352db00
		Virtual Method Slot: 3
