Type: Epic.OnlineServices.Ecom.CatalogOfferInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ServerIndex
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_CatalogNamespace
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Id
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_TitleText
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_DescriptionText
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_LongDescriptionText
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_TechnicalDetailsText_DEPRECATED
		Type: System.IntPtr
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_CurrencyCode
		Type: System.IntPtr
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_PriceResult
		Type: Epic.OnlineServices.Result
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_OriginalPrice_DEPRECATED
		Type: System.UInt32
		Offset in Defining Type: 0x44
		Has Default: False

	Field: m_CurrentPrice_DEPRECATED
		Type: System.UInt32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: m_DiscountPercentage
		Type: System.Byte
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: m_ExpirationTimestamp
		Type: System.Int64
		Offset in Defining Type: 0x50
		Has Default: False

	Field: m_PurchasedCount
		Type: System.UInt32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: m_PurchaseLimit
		Type: System.Int32
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: m_AvailableForPurchase
		Type: System.Int32
		Offset in Defining Type: 0x60
		Has Default: False

	Field: m_OriginalPrice64
		Type: System.UInt64
		Offset in Defining Type: 0x68
		Has Default: False

	Field: m_CurrentPrice64
		Type: System.UInt64
		Offset in Defining Type: 0x70
		Has Default: False

	Field: m_DecimalPoint
		Type: System.UInt32
		Offset in Defining Type: 0x78
		Has Default: False

	Method: get_ServerIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C5C4D0
		Ram Offset 0x180c5d0d0
		Virtual Method Slot: 65535

	Method: set_ServerIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBF740
		Ram Offset 0x180dc0340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_CatalogNamespace:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049AD8B0
		Ram Offset 0x1849ae4b0
		Virtual Method Slot: 65535

	Method: set_CatalogNamespace:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ADC30
		Ram Offset 0x1849ae830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049ADA00
		Ram Offset 0x1849ae600
		Virtual Method Slot: 65535

	Method: set_Id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ADD90
		Ram Offset 0x1849ae990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_TitleText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049ADB50
		Ram Offset 0x1849ae750
		Virtual Method Slot: 65535

	Method: set_TitleText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ADEE0
		Ram Offset 0x1849aeae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DescriptionText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049AD990
		Ram Offset 0x1849ae590
		Virtual Method Slot: 65535

	Method: set_DescriptionText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ADD10
		Ram Offset 0x1849ae910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LongDescriptionText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049ADA70
		Ram Offset 0x1849ae670
		Virtual Method Slot: 65535

	Method: set_LongDescriptionText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ADE00
		Ram Offset 0x1849aea00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_TechnicalDetailsText_DEPRECATED:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049ADAE0
		Ram Offset 0x1849ae6e0
		Virtual Method Slot: 65535

	Method: set_TechnicalDetailsText_DEPRECATED:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ADE70
		Ram Offset 0x1849aea70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_CurrencyCode:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049AD920
		Ram Offset 0x1849ae520
		Virtual Method Slot: 65535

	Method: set_CurrencyCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ADCA0
		Ram Offset 0x1849ae8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_PriceResult:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01A00D40
		Ram Offset 0x181a01940
		Virtual Method Slot: 65535

	Method: set_PriceResult:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A01080
		Ram Offset 0x181a01c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Result
			Default Value: 
	Method: get_OriginalPrice_DEPRECATED:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x01A00E60
		Ram Offset 0x181a01a60
		Virtual Method Slot: 65535

	Method: set_OriginalPrice_DEPRECATED:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A010A0
		Ram Offset 0x181a01ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_CurrentPrice_DEPRECATED:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x006138D0
		Ram Offset 0x1806144d0
		Virtual Method Slot: 65535

	Method: set_CurrentPrice_DEPRECATED:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019FFF60
		Ram Offset 0x181a00b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_DiscountPercentage:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x02555140
		Ram Offset 0x182555d40
		Virtual Method Slot: 65535

	Method: set_DiscountPercentage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ADD80
		Ram Offset 0x1849ae980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte
			Default Value: 
	Method: get_ExpirationTimestamp:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x0010D690
		Ram Offset 0x18010e290
		Virtual Method Slot: 65535

	Method: set_ExpirationTimestamp:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0242D530
		Ram Offset 0x18242e130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: get_PurchasedCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x007C9630
		Ram Offset 0x1807ca230
		Virtual Method Slot: 65535

	Method: set_PurchasedCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E0F090
		Ram Offset 0x180e0fc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_PurchaseLimit:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x007C9610
		Ram Offset 0x1807ca210
		Virtual Method Slot: 65535

	Method: set_PurchaseLimit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E0EDF0
		Ram Offset 0x180e0f9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_AvailableForPurchase:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049AD840
		Ram Offset 0x1849ae440
		Virtual Method Slot: 65535

	Method: set_AvailableForPurchase:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ADBC0
		Ram Offset 0x1849ae7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_OriginalPrice64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0087E8A0
		Ram Offset 0x18087f4a0
		Virtual Method Slot: 65535

	Method: set_OriginalPrice64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0242D520
		Ram Offset 0x18242e120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_CurrentPrice64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x007E8010
		Ram Offset 0x1807e8c10
		Virtual Method Slot: 65535

	Method: set_CurrentPrice64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C394C0
		Ram Offset 0x180c3a0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_DecimalPoint:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x019F57C0
		Ram Offset 0x1819f63c0
		Virtual Method Slot: 65535

	Method: set_DecimalPoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019F57D0
		Ram Offset 0x1819f63d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AD4B0
		Ram Offset 0x1849ae0b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.CatalogOffer
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AD7B0
		Ram Offset 0x1849ae3b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AD410
		Ram Offset 0x1849ae010
		Virtual Method Slot: 5
