Type: Epic.OnlineServices.Ecom.QueryOwnershipTokenOptionsInternal:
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
		File Offset 0x028EFBD0
		Ram Offset 0x1828f0dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: set_CatalogItemIds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EFAD0
		Ram Offset 0x1828f0cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String[]
			Default Value: 
	Method: set_CatalogNamespace:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EFB60
		Ram Offset 0x1828f0d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EF950
		Ram Offset 0x1828f0b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.QueryOwnershipTokenOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EFA40
		Ram Offset 0x1828f0c40
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EF8D0
		Ram Offset 0x1828f0ad0
		Virtual Method Slot: 5
