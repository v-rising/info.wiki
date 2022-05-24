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
		File Offset 0x04A91220
		Ram Offset 0x184a91e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.IdToken
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A91180
		Ram Offset 0x184a91d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.VerifyIdTokenOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A910F0
		Ram Offset 0x184a91cf0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A90F80
		Ram Offset 0x184a91b80
		Virtual Method Slot: 5
