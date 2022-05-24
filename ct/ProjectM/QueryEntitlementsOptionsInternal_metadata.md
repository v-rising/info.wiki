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
		File Offset 0x028E8C40
		Ram Offset 0x1828e9e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: set_EntitlementNames:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E8B40
		Ram Offset 0x1828e9d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String[]
			Default Value: 
	Method: set_IncludeRedeemed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E8BD0
		Ram Offset 0x1828e9dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E8A50
		Ram Offset 0x1828e9c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.QueryEntitlementsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E89C0
		Ram Offset 0x1828e9bc0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E8950
		Ram Offset 0x1828e9b50
		Virtual Method Slot: 5
