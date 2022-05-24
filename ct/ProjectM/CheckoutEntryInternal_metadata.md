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
		File Offset 0x023E2670
		Ram Offset 0x1823e3870
		Virtual Method Slot: 65535

	Method: set_OfferId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E26E0
		Ram Offset 0x1823e38e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E2570
		Ram Offset 0x1823e3770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.CheckoutEntry
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E25E0
		Ram Offset 0x1823e37e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E2510
		Ram Offset 0x1823e3710
		Virtual Method Slot: 5
