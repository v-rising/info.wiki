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
		File Offset 0x025960C0
		Ram Offset 0x1825972c0
		Virtual Method Slot: 65535

	Method: GetConnectionPort:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x00D00F50
		Ram Offset 0x180d02150
		Virtual Method Slot: 65535

	Method: GetIP:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00D0F8A0
		Ram Offset 0x180d10aa0
		Virtual Method Slot: 65535

	Method: GetConnectionAddressString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04F1E570
		Ram Offset 0x184f1f770
		Virtual Method Slot: 65535

	Method: GetQueryAddressString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04F1E5D0
		Ram Offset 0x184f1f7d0
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04F1E5E0
		Ram Offset 0x184f1f7e0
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
		File Offset 0x04F1E4C0
		Ram Offset 0x184f1f6c0
		Virtual Method Slot: 0

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F1E580
		Ram Offset 0x184f1f780
		Virtual Method Slot: 2

	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F1E8C0
		Ram Offset 0x184f1fac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: Steamworks.servernetadr_t
			Default Value: 
		Parameter 1:
			Name: y
			Type: Steamworks.servernetadr_t
			Default Value: 