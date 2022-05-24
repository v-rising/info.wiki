Type: Epic.OnlineServices.Auth.LoginOptionsInternal:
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
		File Offset 0x04C24FB0
		Ram Offset 0x184c25bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.Credentials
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
		File Offset 0x04C24DA0
		Ram Offset 0x184c259a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.LoginOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C24DE0
		Ram Offset 0x184c259e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C24CF0
		Ram Offset 0x184c258f0
		Virtual Method Slot: 5
