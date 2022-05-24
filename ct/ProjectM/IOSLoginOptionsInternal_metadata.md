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
		File Offset 0x0295B3F0
		Ram Offset 0x18295c5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.IOSCredentials
			Default Value: 
	Method: set_ScopeFlags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.AuthScopeFlags
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295B310
		Ram Offset 0x18295c510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.IOSLoginOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295B350
		Ram Offset 0x18295c550
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295B2B0
		Ram Offset 0x18295c4b0
		Virtual Method Slot: 5
