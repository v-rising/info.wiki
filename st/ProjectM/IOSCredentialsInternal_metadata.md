Type: Epic.OnlineServices.Auth.IOSCredentialsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Id
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Token
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_Type
		Type: Epic.OnlineServices.Auth.LoginCredentialType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_SystemAuthCredentialsOptions
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_ExternalType
		Type: Epic.OnlineServices.ExternalCredentialType
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_Id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04ACB240
		Ram Offset 0x184acbe40
		Virtual Method Slot: 65535

	Method: set_Id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACB3A0
		Ram Offset 0x184acbfa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Token:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04ACB330
		Ram Offset 0x184acbf30
		Virtual Method Slot: 65535

	Method: set_Token:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACB490
		Ram Offset 0x184acc090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Type:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.LoginCredentialType
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_Type:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.LoginCredentialType
			Default Value: 
	Method: get_SystemAuthCredentialsOptions:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptions
		File Offset 0x04ACB2B0
		Ram Offset 0x184acbeb0
		Virtual Method Slot: 65535

	Method: set_SystemAuthCredentialsOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACB410
		Ram Offset 0x184acc010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptions
			Default Value: 
	Method: get_ExternalType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ExternalCredentialType
		File Offset 0x00BD09C0
		Ram Offset 0x180bd15c0
		Virtual Method Slot: 65535

	Method: set_ExternalType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD09E0
		Ram Offset 0x180bd15e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ExternalCredentialType
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACB140
		Ram Offset 0x184acbd40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.IOSCredentials
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACB0B0
		Ram Offset 0x184acbcb0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACB030
		Ram Offset 0x184acbc30
		Virtual Method Slot: 5
