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
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_Id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Token:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_Token:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Type:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.LoginCredentialType
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: set_Type:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7E250
		Ram Offset 0x180d7ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.LoginCredentialType
			Default Value: 
	Method: get_SystemAuthCredentialsOptions:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptions
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_SystemAuthCredentialsOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879270
		Ram Offset 0x180879e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.IOSCredentialsSystemAuthCredentialsOptions
			Default Value: 
	Method: get_ExternalType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ExternalCredentialType
		File Offset 0x00830E00
		Ram Offset 0x180831a00
		Virtual Method Slot: 65535

	Method: set_ExternalType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00830E10
		Ram Offset 0x180831a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ExternalCredentialType
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04ACB860
		Ram Offset 0x184acc460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Auth.IOSCredentialsInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACB780
		Ram Offset 0x184acc380
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
