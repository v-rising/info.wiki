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
		File Offset 0x04ACC030
		Ram Offset 0x184accc30
		Virtual Method Slot: 65535

	Method: set_AccountId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACC210
		Ram Offset 0x184acce10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_JsonWebToken:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04ACC120
		Ram Offset 0x184accd20
		Virtual Method Slot: 65535

	Method: set_JsonWebToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACC2F0
		Ram Offset 0x184accef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACBEC0
		Ram Offset 0x184accac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.IdToken
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACBFA0
		Ram Offset 0x184accba0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACBCE0
		Ram Offset 0x184acc8e0
		Virtual Method Slot: 5
