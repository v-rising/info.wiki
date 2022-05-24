Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountOptionsInternal:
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

	Field: m_ExternalAccountId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_AccountType
		Type: Epic.OnlineServices.ExternalAccountType
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F2C80
		Ram Offset 0x1828f3e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: set_ExternalAccountId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F2C10
		Ram Offset 0x1828f3e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_AccountType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ExternalAccountType
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F2AA0
		Ram Offset 0x1828f3ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F2B80
		Ram Offset 0x1828f3d80
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F2A30
		Ram Offset 0x1828f3c30
		Virtual Method Slot: 5
