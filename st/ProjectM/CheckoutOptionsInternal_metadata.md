Type: Epic.OnlineServices.Ecom.CheckoutOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_OverrideCatalogNamespace
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_EntryCount
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_Entries
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B25B0
		Ram Offset 0x1849b31b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: set_OverrideCatalogNamespace:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B2620
		Ram Offset 0x1849b3220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_Entries:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B2520
		Ram Offset 0x1849b3120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Ecom.CheckoutEntry[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B2430
		Ram Offset 0x1849b3030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.CheckoutOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B23A0
		Ram Offset 0x1849b2fa0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B2320
		Ram Offset 0x1849b2f20
		Virtual Method Slot: 5
