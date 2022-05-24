Type: Epic.OnlineServices.Auth.VerifyIdTokenOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_IdToken
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: set_IdToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026E22F0
		Ram Offset 0x1826e34f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.IdToken
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026E2250
		Ram Offset 0x1826e3450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.VerifyIdTokenOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026E21C0
		Ram Offset 0x1826e33c0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026E2050
		Ram Offset 0x1826e3250
		Virtual Method Slot: 5
