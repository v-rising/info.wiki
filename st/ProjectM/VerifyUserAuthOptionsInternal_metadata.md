Type: Epic.OnlineServices.Auth.VerifyUserAuthOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_AuthToken
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: set_AuthToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A92260
		Ram Offset 0x184a92e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.Token
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A921B0
		Ram Offset 0x184a92db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.VerifyUserAuthOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A921D0
		Ram Offset 0x184a92dd0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A92150
		Ram Offset 0x184a92d50
		Virtual Method Slot: 5
