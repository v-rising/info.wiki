Type: Epic.OnlineServices.Ecom.QueryEntitlementsOptionsInternal:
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

	Field: m_EntitlementNames
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_EntitlementNameCount
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_IncludeRedeemed
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF02B0
		Ram Offset 0x184af0eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: set_EntitlementNames:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF01B0
		Ram Offset 0x184af0db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String[]
			Default Value: 
	Method: set_IncludeRedeemed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF0240
		Ram Offset 0x184af0e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF00C0
		Ram Offset 0x184af0cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.QueryEntitlementsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF0030
		Ram Offset 0x184af0c30
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AEFFC0
		Ram Offset 0x184af0bc0
		Virtual Method Slot: 5
