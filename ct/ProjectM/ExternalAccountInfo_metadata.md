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
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: set_ProductUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_DisplayName:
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
		Return Type: System.String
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
			Type: System.String
			Default Value: 
	Method: get_AccountIdType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ExternalAccountType
		File Offset 0x00C76B10
		Ram Offset 0x180c77d10
		Virtual Method Slot: 65535

	Method: set_AccountIdType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E48A10
		Ram Offset 0x180e49c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ExternalAccountType
			Default Value: 
	Method: get_LastLoginTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x01E39960
		Ram Offset 0x181e3ab60
		Virtual Method Slot: 65535

	Method: set_LastLoginTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E39980
		Ram Offset 0x181e3ab80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0225B130
		Ram Offset 0x18225c330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Connect.ExternalAccountInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0225B050
		Ram Offset 0x18225c250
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
