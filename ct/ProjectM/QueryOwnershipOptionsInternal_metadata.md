Type: Epic.OnlineServices.Ecom.QueryOwnershipOptionsInternal:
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

	Field: m_CatalogItemIds
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_CatalogItemIdCount
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_CatalogNamespace
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EF3C0
		Ram Offset 0x1828f05c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: set_CatalogItemIds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EF2C0
		Ram Offset 0x1828f04c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String[]
			Default Value: 
	Method: set_CatalogNamespace:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EF350
		Ram Offset 0x1828f0550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EF1D0
		Ram Offset 0x1828f03d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.QueryOwnershipOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EF140
		Ram Offset 0x1828f0340
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EF0C0
		Ram Offset 0x1828f02c0
		Virtual Method Slot: 5
