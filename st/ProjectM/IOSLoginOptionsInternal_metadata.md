Type: Epic.OnlineServices.Auth.IOSLoginOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Credentials
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ScopeFlags
		Type: Epic.OnlineServices.Auth.AuthScopeFlags
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_Credentials:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACBBF0
		Ram Offset 0x184acc7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.IOSCredentials
			Default Value: 
	Method: set_ScopeFlags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.AuthScopeFlags
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACBB10
		Ram Offset 0x184acc710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.IOSLoginOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACBB50
		Ram Offset 0x184acc750
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACBAB0
		Ram Offset 0x184acc6b0
		Virtual Method Slot: 5
