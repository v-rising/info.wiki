Type: Epic.OnlineServices.Ecom.CheckoutEntryInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_OfferId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_OfferId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049B2000
		Ram Offset 0x1849b2c00
		Virtual Method Slot: 65535

	Method: set_OfferId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B2070
		Ram Offset 0x1849b2c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B1F00
		Ram Offset 0x1849b2b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.CheckoutEntry
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B1F70
		Ram Offset 0x1849b2b70
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B1EA0
		Ram Offset 0x1849b2aa0
		Virtual Method Slot: 5
