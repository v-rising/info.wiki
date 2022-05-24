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
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: set_App:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ClientId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_ClientId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AccountId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_AccountId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_AccessToken:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_AccessToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ExpiresIn:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x02C38BA0
		Ram Offset 0x182c39da0
		Virtual Method Slot: 65535

	Method: set_ExpiresIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C38BC0
		Ram Offset 0x182c39dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 
	Method: get_ExpiresAt:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E10
		Ram Offset 0x180c73010
		Virtual Method Slot: 65535

	Method: set_ExpiresAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81BA0
		Ram Offset 0x180c82da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AuthType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.AuthTokenType
		File Offset 0x00C945D0
		Ram Offset 0x180c957d0
		Virtual Method Slot: 65535

	Method: set_AuthType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C94930
		Ram Offset 0x180c95b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.AuthTokenType
			Default Value: 
	Method: get_RefreshToken:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71F10
		Ram Offset 0x180c73110
		Virtual Method Slot: 65535

	Method: set_RefreshToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81B90
		Ram Offset 0x180c82d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_RefreshExpiresIn:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x02C38BB0
		Ram Offset 0x182c39db0
		Virtual Method Slot: 65535

	Method: set_RefreshExpiresIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C38BD0
		Ram Offset 0x182c39dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 
	Method: get_RefreshExpiresAt:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71F20
		Ram Offset 0x180c73120
		Virtual Method Slot: 65535

	Method: set_RefreshExpiresAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C82C60
		Ram Offset 0x180c83e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02C385D0
		Ram Offset 0x182c397d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Auth.TokenInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C38AA0
		Ram Offset 0x182c39ca0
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
