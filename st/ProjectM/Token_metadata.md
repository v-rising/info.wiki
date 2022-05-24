Type: Epic.OnlineServices.Auth.Token:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: <App>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <ClientId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <AccountId>k__BackingField
		Type: Epic.OnlineServices.EpicAccountId
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <AccessToken>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <ExpiresIn>k__BackingField
		Type: System.Double
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <ExpiresAt>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <AuthType>k__BackingField
		Type: Epic.OnlineServices.Auth.AuthTokenType
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <RefreshToken>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <RefreshExpiresIn>k__BackingField
		Type: System.Double
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <RefreshExpiresAt>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x58
		Has Default: False

	Method: get_App:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_App:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ClientId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_ClientId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AccountId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_AccountId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_AccessToken:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_AccessToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879270
		Ram Offset 0x180879e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ExpiresIn:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x04BCBB40
		Ram Offset 0x184bcc740
		Virtual Method Slot: 65535

	Method: set_ExpiresIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCBB60
		Ram Offset 0x184bcc760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 
	Method: get_ExpiresAt:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: set_ExpiresAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879910
		Ram Offset 0x18087a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AuthType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.AuthTokenType
		File Offset 0x01A00D40
		Ram Offset 0x181a01940
		Virtual Method Slot: 65535

	Method: set_AuthType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A01080
		Ram Offset 0x181a01c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.AuthTokenType
			Default Value: 
	Method: get_RefreshToken:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x007C9620
		Ram Offset 0x1807ca220
		Virtual Method Slot: 65535

	Method: set_RefreshToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E8E0
		Ram Offset 0x18087f4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_RefreshExpiresIn:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x04BCBB50
		Ram Offset 0x184bcc750
		Virtual Method Slot: 65535

	Method: set_RefreshExpiresIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCBB70
		Ram Offset 0x184bcc770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 
	Method: get_RefreshExpiresAt:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0087E890
		Ram Offset 0x18087f490
		Virtual Method Slot: 65535

	Method: set_RefreshExpiresAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E900
		Ram Offset 0x18087f500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04BCB570
		Ram Offset 0x184bcc170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Auth.TokenInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCBA40
		Ram Offset 0x184bcc640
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
