Type: Epic.OnlineServices.Auth.LinkAccountOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LinkAccountFlags
		Type: Epic.OnlineServices.Auth.LinkAccountFlags
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_ContinuanceToken
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_LinkAccountFlags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBF740
		Ram Offset 0x180dc0340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.LinkAccountFlags
			Default Value: 
	Method: set_ContinuanceToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E5060
		Ram Offset 0x1849e5c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ContinuanceToken
			Default Value: 
	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E5140
		Ram Offset 0x1849e5d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E4EF0
		Ram Offset 0x1849e5af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.LinkAccountOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E4FD0
		Ram Offset 0x1849e5bd0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E4CA0
		Ram Offset 0x1849e58a0
		Virtual Method Slot: 5
