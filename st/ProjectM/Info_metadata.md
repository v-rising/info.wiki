Type: Epic.OnlineServices.Presence.Info:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: <Status>k__BackingField
		Type: Epic.OnlineServices.Presence.Status
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <UserId>k__BackingField
		Type: Epic.OnlineServices.EpicAccountId
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <ProductId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <ProductVersion>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <Platform>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <RichText>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <Records>k__BackingField
		Type: Epic.OnlineServices.Presence.DataRecord[]
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <ProductName>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Method: get_Status:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Presence.Status
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_Status:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Presence.Status
			Default Value: 
	Method: get_UserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_UserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_ProductId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_ProductId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ProductVersion:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_ProductVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879270
		Ram Offset 0x180879e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Platform:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: set_Platform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879920
		Ram Offset 0x18087a520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_RichText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: set_RichText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879910
		Ram Offset 0x18087a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Records:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Presence.DataRecord[]
		File Offset 0x0010D660
		Ram Offset 0x18010e260
		Virtual Method Slot: 65535

	Method: set_Records:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E930
		Ram Offset 0x18087f530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Presence.DataRecord[]
			Default Value: 
	Method: get_ProductName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x007C9620
		Ram Offset 0x1807ca220
		Virtual Method Slot: 65535

	Method: set_ProductName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E8E0
		Ram Offset 0x18087f4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AD0460
		Ram Offset 0x184ad1060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Presence.InfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD08F0
		Ram Offset 0x184ad14f0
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
