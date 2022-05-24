Type: Epic.OnlineServices.Auth.CredentialsInternal:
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
		File Offset 0x02AD77B0
		Ram Offset 0x182ad89b0
		Virtual Method Slot: 65535

	Method: set_Id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD7900
		Ram Offset 0x182ad8b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Token:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02AD7890
		Ram Offset 0x182ad8a90
		Virtual Method Slot: 65535

	Method: set_Token:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD7970
		Ram Offset 0x182ad8b70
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
		Return Type: System.IntPtr
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_SystemAuthCredentialsOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD82D0
		Ram Offset 0x181dd94d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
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
		File Offset 0x02AD7620
		Ram Offset 0x182ad8820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.Credentials
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD7590
		Ram Offset 0x182ad8790
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD7420
		Ram Offset 0x182ad8620
		Virtual Method Slot: 5
