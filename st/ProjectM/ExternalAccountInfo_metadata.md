Type: Epic.OnlineServices.Connect.ExternalAccountInfo:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: <ProductUserId>k__BackingField
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <DisplayName>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <AccountId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <AccountIdType>k__BackingField
		Type: Epic.OnlineServices.ExternalAccountType
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <LastLoginTime>k__BackingField
		Type: System.Nullable`1<System.DateTimeOffset>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: get_ProductUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_ProductUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_DisplayName:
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
		Return Type: System.String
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
			Type: System.String
			Default Value: 
	Method: get_AccountIdType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ExternalAccountType
		File Offset 0x00BD09C0
		Ram Offset 0x180bd15c0
		Virtual Method Slot: 65535

	Method: set_AccountIdType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD09E0
		Ram Offset 0x180bd15e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ExternalAccountType
			Default Value: 
	Method: get_LastLoginTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x047F3D40
		Ram Offset 0x1847f4940
		Virtual Method Slot: 65535

	Method: set_LastLoginTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047F3D60
		Ram Offset 0x1847f4960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048F2020
		Ram Offset 0x1848f2c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Connect.ExternalAccountInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F1F40
		Ram Offset 0x1848f2b40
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
