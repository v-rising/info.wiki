Type: Steamworks.servernetadr_t:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: m_usConnectionPort
		Type: System.UInt16
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_usQueryPort
		Type: System.UInt16
		Offset in Defining Type: 0x2
		Has Default: False

	Field: m_unIP
		Type: System.UInt32
		Offset in Defining Type: 0x4
		Has Default: False

	Method: GetQueryPort:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x00DBC730
		Ram Offset 0x180dbd330
		Virtual Method Slot: 65535

	Method: GetConnectionPort:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x00704660
		Ram Offset 0x180705260
		Virtual Method Slot: 65535

	Method: GetIP:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00C5C4D0
		Ram Offset 0x180c5d0d0
		Virtual Method Slot: 65535

	Method: GetConnectionAddressString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03763600
		Ram Offset 0x183764200
		Virtual Method Slot: 65535

	Method: GetQueryAddressString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03763660
		Ram Offset 0x183764260
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03763670
		Ram Offset 0x183764270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unIP
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: usPort
			Type: System.UInt16
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03763550
		Ram Offset 0x183764150
		Virtual Method Slot: 0

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03763610
		Ram Offset 0x183764210
		Virtual Method Slot: 2

	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03763950
		Ram Offset 0x183764550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: Steamworks.servernetadr_t
			Default Value: 
		Parameter 1:
			Name: y
			Type: Steamworks.servernetadr_t
			Default Value: 