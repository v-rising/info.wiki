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
		File Offset 0x00D0F8A0
		Ram Offset 0x180d10aa0
		Virtual Method Slot: 65535

	Method: set_ServerIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0129BC80
		Ram Offset 0x18129ce80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_CatalogNamespace:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DDEE0
		Ram Offset 0x1823df0e0
		Virtual Method Slot: 65535

	Method: set_CatalogNamespace:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DE260
		Ram Offset 0x1823df460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DE030
		Ram Offset 0x1823df230
		Virtual Method Slot: 65535

	Method: set_Id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DE3C0
		Ram Offset 0x1823df5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_TitleText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DE180
		Ram Offset 0x1823df380
		Virtual Method Slot: 65535

	Method: set_TitleText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DE520
		Ram Offset 0x1823df720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DescriptionText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DDFC0
		Ram Offset 0x1823df1c0
		Virtual Method Slot: 65535

	Method: set_DescriptionText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DE340
		Ram Offset 0x1823df540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LongDescriptionText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DE0A0
		Ram Offset 0x1823df2a0
		Virtual Method Slot: 65535

	Method: set_LongDescriptionText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DE430
		Ram Offset 0x1823df630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_TechnicalDetailsText_DEPRECATED:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DE110
		Ram Offset 0x1823df310
		Virtual Method Slot: 65535

	Method: set_TechnicalDetailsText_DEPRECATED:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DE4B0
		Ram Offset 0x1823df6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_CurrencyCode:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DDF50
		Ram Offset 0x1823df150
		Virtual Method Slot: 65535

	Method: set_CurrencyCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DE2D0
		Ram Offset 0x1823df4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_PriceResult:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x00C945D0
		Ram Offset 0x180c957d0
		Virtual Method Slot: 65535

	Method: set_PriceResult:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C94930
		Ram Offset 0x180c95b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Result
			Default Value: 
	Method: get_OriginalPrice_DEPRECATED:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00C94700
		Ram Offset 0x180c95900
		Virtual Method Slot: 65535

	Method: set_OriginalPrice_DEPRECATED:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C94960
		Ram Offset 0x180c95b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_CurrentPrice_DEPRECATED:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00C74630
		Ram Offset 0x180c75830
		Virtual Method Slot: 65535

	Method: set_CurrentPrice_DEPRECATED:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C937D0
		Ram Offset 0x180c949d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_DiscountPercentage:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x00EB7380
		Ram Offset 0x180eb8580
		Virtual Method Slot: 65535

	Method: set_DiscountPercentage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DE3B0
		Ram Offset 0x1823df5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte
			Default Value: 
	Method: get_ExpirationTimestamp:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x00C74560
		Ram Offset 0x180c75760
		Virtual Method Slot: 65535

	Method: set_ExpirationTimestamp:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FA5BD0
		Ram Offset 0x180fa6dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: get_PurchasedCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00C81F80
		Ram Offset 0x180c83180
		Virtual Method Slot: 65535

	Method: set_PurchasedCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81FA0
		Ram Offset 0x180c831a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_PurchaseLimit:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C88AF0
		Ram Offset 0x180c89cf0
		Virtual Method Slot: 65535

	Method: set_PurchaseLimit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C88B00
		Ram Offset 0x180c89d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_AvailableForPurchase:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x023DDE70
		Ram Offset 0x1823df070
		Virtual Method Slot: 65535

	Method: set_AvailableForPurchase:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DE1F0
		Ram Offset 0x1823df3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_OriginalPrice64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C829B0
		Ram Offset 0x180c83bb0
		Virtual Method Slot: 65535

	Method: set_OriginalPrice64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DE4A0
		Ram Offset 0x1823df6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_CurrentPrice64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C71E50
		Ram Offset 0x180c73050
		Virtual Method Slot: 65535

	Method: set_CurrentPrice64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02383630
		Ram Offset 0x182384830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_DecimalPoint:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00C89030
		Ram Offset 0x180c8a230
		Virtual Method Slot: 65535

	Method: set_DecimalPoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C89040
		Ram Offset 0x180c8a240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DDAE0
		Ram Offset 0x1823dece0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.CatalogOffer
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DDDE0
		Ram Offset 0x1823defe0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DDA40
		Ram Offset 0x1823dec40
		Virtual Method Slot: 5
