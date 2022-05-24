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
		File Offset 0x0295AA40
		Ram Offset 0x18295bc40
		Virtual Method Slot: 65535

	Method: set_Id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295ABA0
		Ram Offset 0x18295bda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Token:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0295AB30
		Ram Offset 0x18295bd30
		Virtual Method Slot: 65535

	Method: set_Token:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295AC90
		Ram Offset 0x18295be90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Type:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.LoginCredentialType
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: set_Type:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.LoginCredentialType
			Default Value: 
	Method: get_SystemAuthCredentialsOptions:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptions
		File Offset 0x0295AAB0
		Ram Offset 0x18295bcb0
		Virtual Method Slot: 65535

	Method: set_SystemAuthCredentialsOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295AC10
		Ram Offset 0x18295be10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptions
			Default Value: 
	Method: get_ExternalType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ExternalCredentialType
		File Offset 0x00C76B10
		Ram Offset 0x180c77d10
		Virtual Method Slot: 65535

	Method: set_ExternalType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E48A10
		Ram Offset 0x180e49c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ExternalCredentialType
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295A940
		Ram Offset 0x18295bb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.IOSCredentials
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295A8B0
		Ram Offset 0x18295bab0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295A830
		Ram Offset 0x18295ba30
		Virtual Method Slot: 5
