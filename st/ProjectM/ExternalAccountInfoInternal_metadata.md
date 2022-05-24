Type: Epic.OnlineServices.Connect.ExternalAccountInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ProductUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_DisplayName
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_AccountId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_AccountIdType
		Type: Epic.OnlineServices.ExternalAccountType
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_LastLoginTime
		Type: System.Int64
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_ProductUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x048F1CF0
		Ram Offset 0x1848f28f0
		Virtual Method Slot: 65535

	Method: set_ProductUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F1ED0
		Ram Offset 0x1848f2ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x048F1BF0
		Ram Offset 0x1848f27f0
		Virtual Method Slot: 65535

	Method: set_DisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F1DE0
		Ram Offset 0x1848f29e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AccountId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x048F1B80
		Ram Offset 0x1848f2780
		Virtual Method Slot: 65535

	Method: set_AccountId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F1D70
		Ram Offset 0x1848f2970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AccountIdType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ExternalAccountType
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: set_AccountIdType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7E250
		Ram Offset 0x180d7ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ExternalAccountType
			Default Value: 
	Method: get_LastLoginTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x048F1C60
		Ram Offset 0x1848f2860
		Virtual Method Slot: 65535

	Method: set_LastLoginTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F1E50
		Ram Offset 0x1848f2a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F1950
		Ram Offset 0x1848f2550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Connect.ExternalAccountInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F1AF0
		Ram Offset 0x1848f26f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F18D0
		Ram Offset 0x1848f24d0
		Virtual Method Slot: 5
