Type: Epic.OnlineServices.Auth.DeletePersistentAuthOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_RefreshToken
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: set_RefreshToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C6C50
		Ram Offset 0x1849c7850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C6B50
		Ram Offset 0x1849c7750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.DeletePersistentAuthOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C6BC0
		Ram Offset 0x1849c77c0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C6AF0
		Ram Offset 0x1849c76f0
		Virtual Method Slot: 5
