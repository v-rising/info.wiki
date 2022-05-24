Type: Epic.OnlineServices.Auth.IOSCredentials:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: <Id>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <Token>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <Type>k__BackingField
		Type: Epic.OnlineServices.Auth.LoginCredentialType
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <SystemAuthCredentialsOptions>k__BackingField
		Type: Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptions
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <ExternalType>k__BackingField
		Type: Epic.OnlineServices.ExternalCredentialType
		Offset in Defining Type: 0x30
		Has Default: False

	Method: get_Id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: set_Id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Token:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_Token:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Type:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.LoginCredentialType
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: set_Type:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7A390
		Ram Offset 0x180d7b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.LoginCredentialType
			Default Value: 
	Method: get_SystemAuthCredentialsOptions:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptions
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_SystemAuthCredentialsOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptions
			Default Value: 
	Method: get_ExternalType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ExternalCredentialType
		File Offset 0x00C76AB0
		Ram Offset 0x180c77cb0
		Virtual Method Slot: 65535

	Method: set_ExternalType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC8780
		Ram Offset 0x180cc9980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ExternalCredentialType
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0295B060
		Ram Offset 0x18295c260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Auth.IOSCredentialsInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295AF80
		Ram Offset 0x18295c180
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
