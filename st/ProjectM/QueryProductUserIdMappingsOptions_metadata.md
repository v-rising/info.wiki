Type: Epic.OnlineServices.Connect.QueryProductUserIdMappingsOptions:
	Base Class: 
		System.Object

	Interfaces:

	Field: <LocalUserId>k__BackingField
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <AccountIdType_DEPRECATED>k__BackingField
		Type: Epic.OnlineServices.ExternalAccountType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <ProductUserIds>k__BackingField
		Type: Epic.OnlineServices.ProductUserId[]
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_AccountIdType_DEPRECATED:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ExternalAccountType
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_AccountIdType_DEPRECATED:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ExternalAccountType
			Default Value: 
	Method: get_ProductUserIds:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId[]
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_ProductUserIds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId[]
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
