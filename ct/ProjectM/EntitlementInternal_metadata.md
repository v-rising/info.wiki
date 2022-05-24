Type: Epic.OnlineServices.Ecom.EntitlementInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_EntitlementName
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_EntitlementId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_CatalogItemId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ServerIndex
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_Redeemed
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: m_EndTimestamp
		Type: System.Int64
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_EntitlementName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x024FE500
		Ram Offset 0x1824ff700
		Virtual Method Slot: 65535

	Method: set_EntitlementName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FE6C0
		Ram Offset 0x1824ff8c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_EntitlementId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x024FE490
		Ram Offset 0x1824ff690
		Virtual Method Slot: 65535

	Method: set_EntitlementId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FE650
		Ram Offset 0x1824ff850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_CatalogItemId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x024FE420
		Ram Offset 0x1824ff620
		Virtual Method Slot: 65535

	Method: set_CatalogItemId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FE5E0
		Ram Offset 0x1824ff7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ServerIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: set_ServerIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7A390
		Ram Offset 0x180d7b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Redeemed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x024FE570
		Ram Offset 0x1824ff770
		Virtual Method Slot: 65535

	Method: set_Redeemed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FE730
		Ram Offset 0x1824ff930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_EndTimestamp:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_EndTimestamp:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD82E0
		Ram Offset 0x181dd94e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FE200
		Ram Offset 0x1824ff400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.Entitlement
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FE390
		Ram Offset 0x1824ff590
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FE180
		Ram Offset 0x1824ff380
		Virtual Method Slot: 5
