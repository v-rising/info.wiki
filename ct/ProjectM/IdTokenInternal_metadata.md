Type: Epic.OnlineServices.Auth.IdTokenInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_AccountId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_JsonWebToken
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_AccountId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x0295B830
		Ram Offset 0x18295ca30
		Virtual Method Slot: 65535

	Method: set_AccountId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295BA10
		Ram Offset 0x18295cc10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_JsonWebToken:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0295B920
		Ram Offset 0x18295cb20
		Virtual Method Slot: 65535

	Method: set_JsonWebToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295BAF0
		Ram Offset 0x18295ccf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295B6C0
		Ram Offset 0x18295c8c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.IdToken
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295B7A0
		Ram Offset 0x18295c9a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295B4E0
		Ram Offset 0x18295c6e0
		Virtual Method Slot: 5
