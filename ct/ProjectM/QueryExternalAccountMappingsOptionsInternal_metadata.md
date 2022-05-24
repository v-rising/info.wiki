Type: Epic.OnlineServices.Connect.QueryExternalAccountMappingsOptionsInternal:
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

	Field: m_AccountIdType
		Type: Epic.OnlineServices.ExternalAccountType
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ExternalAccountIds
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ExternalAccountIdCount
		Type: System.UInt32
		Offset in Defining Type: 0x20
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E93D0
		Ram Offset 0x1828ea5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_AccountIdType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ExternalAccountType
			Default Value: 
	Method: set_ExternalAccountIds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E9340
		Ram Offset 0x1828ea540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E92A0
		Ram Offset 0x1828ea4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Connect.QueryExternalAccountMappingsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E9210
		Ram Offset 0x1828ea410
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E91A0
		Ram Offset 0x1828ea3a0
		Virtual Method Slot: 5
