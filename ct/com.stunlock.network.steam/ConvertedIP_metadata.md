Type: Stunlock.Network.Steam.Wrapper.ConvertedIP:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: IP_UInt
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: IP_String
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C97260
		Ram Offset 0x180c98460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ip_uint
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: ip_string
			Type: System.String
			Default Value: 
	Method: FromUInt32:
		Accessibility: Public
		Return Type: Stunlock.Network.Steam.Wrapper.ConvertedIP
		File Offset 0x05D74500
		Ram Offset 0x185d75700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ip_uint
			Type: System.UInt32
			Default Value: 