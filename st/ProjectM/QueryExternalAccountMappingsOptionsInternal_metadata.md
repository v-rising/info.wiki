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
		File Offset 0x04AF0A40
		Ram Offset 0x184af1640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_AccountIdType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ExternalAccountType
			Default Value: 
	Method: set_ExternalAccountIds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF09B0
		Ram Offset 0x184af15b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF0910
		Ram Offset 0x184af1510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Connect.QueryExternalAccountMappingsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF0880
		Ram Offset 0x184af1480
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF0810
		Ram Offset 0x184af1410
		Virtual Method Slot: 5
