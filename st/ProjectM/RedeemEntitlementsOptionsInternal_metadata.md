Type: Epic.OnlineServices.Ecom.RedeemEntitlementsOptionsInternal:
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

	Field: m_EntitlementIdCount
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_EntitlementIds
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FDCB0
		Ram Offset 0x1849fe8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: set_EntitlementIds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FDC20
		Ram Offset 0x1849fe820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FDB80
		Ram Offset 0x1849fe780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.RedeemEntitlementsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FDAF0
		Ram Offset 0x1849fe6f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FDA80
		Ram Offset 0x1849fe680
		Virtual Method Slot: 5
