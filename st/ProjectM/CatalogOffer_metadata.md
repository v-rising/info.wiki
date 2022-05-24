Type: Epic.OnlineServices.Ecom.CatalogOffer:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: <ServerIndex>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <CatalogNamespace>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <Id>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <TitleText>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <DescriptionText>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <LongDescriptionText>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <TechnicalDetailsText_DEPRECATED>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <CurrencyCode>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <PriceResult>k__BackingField
		Type: Epic.OnlineServices.Result
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <OriginalPrice_DEPRECATED>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x54
		Has Default: False

	Field: <CurrentPrice_DEPRECATED>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <DiscountPercentage>k__BackingField
		Type: System.Byte
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: <ExpirationTimestamp>k__BackingField
		Type: System.Int64
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <PurchasedCount>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <PurchaseLimit>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: <AvailableForPurchase>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <OriginalPrice64>k__BackingField
		Type: System.UInt64
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <CurrentPrice64>k__BackingField
		Type: System.UInt64
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <DecimalPoint>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x88
		Has Default: False

	Method: get_ServerIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_ServerIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_CatalogNamespace:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_CatalogNamespace:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_Id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_TitleText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_TitleText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879270
		Ram Offset 0x180879e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DescriptionText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: set_DescriptionText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879920
		Ram Offset 0x18087a520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LongDescriptionText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: set_LongDescriptionText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879910
		Ram Offset 0x18087a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_TechnicalDetailsText_DEPRECATED:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0010D660
		Ram Offset 0x18010e260
		Virtual Method Slot: 65535

	Method: set_TechnicalDetailsText_DEPRECATED:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E930
		Ram Offset 0x18087f530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_CurrencyCode:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x007C9620
		Ram Offset 0x1807ca220
		Virtual Method Slot: 65535

	Method: set_CurrencyCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E8E0
		Ram Offset 0x18087f4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_PriceResult:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x007C9600
		Ram Offset 0x1807ca200
		Virtual Method Slot: 65535

	Method: set_PriceResult:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01132A60
		Ram Offset 0x181133660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Result
			Default Value: 
	Method: get_OriginalPrice_DEPRECATED:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x007C9640
		Ram Offset 0x1807ca240
		Virtual Method Slot: 65535

	Method: set_OriginalPrice_DEPRECATED:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02206C30
		Ram Offset 0x182207830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_CurrentPrice_DEPRECATED:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x007C9630
		Ram Offset 0x1807ca230
		Virtual Method Slot: 65535

	Method: set_CurrentPrice_DEPRECATED:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E0F090
		Ram Offset 0x180e0fc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_DiscountPercentage:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x01546790
		Ram Offset 0x181547390
		Virtual Method Slot: 65535

	Method: set_DiscountPercentage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015467B0
		Ram Offset 0x1815473b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte
			Default Value: 
	Method: get_ExpirationTimestamp:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x0010D680
		Ram Offset 0x18010e280
		Virtual Method Slot: 65535

	Method: set_ExpirationTimestamp:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0242D540
		Ram Offset 0x18242e140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: get_PurchasedCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x019EF5B0
		Ram Offset 0x1819f01b0
		Virtual Method Slot: 65535

	Method: set_PurchasedCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019EF5C0
		Ram Offset 0x1819f01c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_PurchaseLimit:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00E0E280
		Ram Offset 0x180e0ee80
		Virtual Method Slot: 65535

	Method: set_PurchaseLimit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E0EDE0
		Ram Offset 0x180e0f9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_AvailableForPurchase:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x023D3CD0
		Ram Offset 0x1823d48d0
		Virtual Method Slot: 65535

	Method: set_AvailableForPurchase:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023D3F10
		Ram Offset 0x1823d4b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_OriginalPrice64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x007E8060
		Ram Offset 0x1807e8c60
		Virtual Method Slot: 65535

	Method: set_OriginalPrice64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0242D560
		Ram Offset 0x18242e160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_CurrentPrice64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x007E7FA0
		Ram Offset 0x1807e8ba0
		Virtual Method Slot: 65535

	Method: set_CurrentPrice64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AE6C0
		Ram Offset 0x1849af2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_DecimalPoint:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x007CFF30
		Ram Offset 0x1807d0b30
		Virtual Method Slot: 65535

	Method: set_DecimalPoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007CFF40
		Ram Offset 0x1807d0b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x049ADF50
		Ram Offset 0x1849aeb50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Ecom.CatalogOfferInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AE580
		Ram Offset 0x1849af180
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
