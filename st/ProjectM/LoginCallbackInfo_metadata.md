Type: Epic.OnlineServices.Auth.LoginCallbackInfo:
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

	Field: <PinGrantInfo>k__BackingField
		Type: Epic.OnlineServices.Auth.PinGrantInfo
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <ContinuanceToken>k__BackingField
		Type: Epic.OnlineServices.ContinuanceToken
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <AccountFeatureRestrictedInfo>k__BackingField
		Type: Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <SelectedAccountId>k__BackingField
		Type: Epic.OnlineServices.EpicAccountId
		Offset in Defining Type: 0x40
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
	Method: get_PinGrantInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.PinGrantInfo
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_PinGrantInfo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879270
		Ram Offset 0x180879e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.PinGrantInfo
			Default Value: 
	Method: get_ContinuanceToken:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ContinuanceToken
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: set_ContinuanceToken:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879920
		Ram Offset 0x18087a520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ContinuanceToken
			Default Value: 
	Method: get_AccountFeatureRestrictedInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: set_AccountFeatureRestrictedInfo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879910
		Ram Offset 0x18087a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo
			Default Value: 
	Method: get_SelectedAccountId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x0010D660
		Ram Offset 0x18010e260
		Virtual Method Slot: 65535

	Method: set_SelectedAccountId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0087E930
		Ram Offset 0x18087f530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: GetResultCode:
		Accessibility: Public
		Return Type: System.Nullable`1<Epic.OnlineServices.Result>
		File Offset 0x04C243F0
		Ram Offset 0x184c24ff0
		Virtual Method Slot: 5

	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04C24650
		Ram Offset 0x184c25250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Auth.LoginCallbackInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C24570
		Ram Offset 0x184c25170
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
