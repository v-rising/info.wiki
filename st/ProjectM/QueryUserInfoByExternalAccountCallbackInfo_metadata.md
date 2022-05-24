Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ICallbackInfo
		Epic.OnlineServices.ISettable

	Field: <ResultCode>k__BackingField
		Type: Epic.OnlineServices.Result
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <ClientData>k__BackingField
		Type: System.Object
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <LocalUserId>k__BackingField
		Type: Epic.OnlineServices.EpicAccountId
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <ExternalAccountId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <AccountType>k__BackingField
		Type: Epic.OnlineServices.ExternalAccountType
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <TargetUserId>k__BackingField
		Type: Epic.OnlineServices.EpicAccountId
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_ResultCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_ResultCode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Result
			Default Value: 
	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 4

	Method: set_ClientData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_LocalUserId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_ExternalAccountId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_ExternalAccountId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879270
		Ram Offset 0x180879e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AccountType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ExternalAccountType
		File Offset 0x00830E00
		Ram Offset 0x180831a00
		Virtual Method Slot: 65535

	Method: set_AccountType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00830E10
		Ram Offset 0x180831a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ExternalAccountType
			Default Value: 
	Method: get_TargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: set_TargetUserId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879910
		Ram Offset 0x18087a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: GetResultCode:
		Accessibility: Public
		Return Type: System.Nullable`1<Epic.OnlineServices.Result>
		File Offset 0x04AF9CA0
		Ram Offset 0x184afa8a0
		Virtual Method Slot: 5

	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AF9DD0
		Ram Offset 0x184afa9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF9CF0
		Ram Offset 0x184afa8f0
		Virtual Method Slot: 6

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
