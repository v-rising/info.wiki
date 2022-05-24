Type: Epic.OnlineServices.Ecom.CatalogItemInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_CatalogNamespace
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Id
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_EntitlementName
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_TitleText
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_DescriptionText
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_LongDescriptionText
		Type: System.IntPtr
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_TechnicalDetailsText
		Type: System.IntPtr
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_DeveloperText
		Type: System.IntPtr
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_ItemType
		Type: Epic.OnlineServices.Ecom.EcomItemType
		Offset in Defining Type: 0x48
		Has Default: False

	Field: m_EntitlementEndTimestamp
		Type: System.Int64
		Offset in Defining Type: 0x50
		Has Default: False

	Method: get_CatalogNamespace:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DCCF0
		Ram Offset 0x1823ddef0
		Virtual Method Slot: 65535

	Method: set_CatalogNamespace:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DD070
		Ram Offset 0x1823de270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DCEB0
		Ram Offset 0x1823de0b0
		Virtual Method Slot: 65535

	Method: set_Id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DD230
		Ram Offset 0x1823de430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_EntitlementName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DCE40
		Ram Offset 0x1823de040
		Virtual Method Slot: 65535

	Method: set_EntitlementName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DD1C0
		Ram Offset 0x1823de3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_TitleText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DD000
		Ram Offset 0x1823de200
		Virtual Method Slot: 65535

	Method: set_TitleText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DD380
		Ram Offset 0x1823de580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DescriptionText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DCD60
		Ram Offset 0x1823ddf60
		Virtual Method Slot: 65535

	Method: set_DescriptionText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DD0E0
		Ram Offset 0x1823de2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LongDescriptionText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DCF20
		Ram Offset 0x1823de120
		Virtual Method Slot: 65535

	Method: set_LongDescriptionText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DD2A0
		Ram Offset 0x1823de4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_TechnicalDetailsText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DCF90
		Ram Offset 0x1823de190
		Virtual Method Slot: 65535

	Method: set_TechnicalDetailsText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DD310
		Ram Offset 0x1823de510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DeveloperText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DCDD0
		Ram Offset 0x1823ddfd0
		Virtual Method Slot: 65535

	Method: set_DeveloperText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DD150
		Ram Offset 0x1823de350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ItemType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Ecom.EcomItemType
		File Offset 0x00C74630
		Ram Offset 0x180c75830
		Virtual Method Slot: 65535

	Method: set_ItemType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C937D0
		Ram Offset 0x180c949d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Ecom.EcomItemType
			Default Value: 
	Method: get_EntitlementEndTimestamp:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x00C74560
		Ram Offset 0x180c75760
		Virtual Method Slot: 65535

	Method: set_EntitlementEndTimestamp:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FA5BD0
		Ram Offset 0x180fa6dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DCA30
		Ram Offset 0x1823ddc30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.CatalogItem
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DC9A0
		Ram Offset 0x1823ddba0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DC8F0
		Ram Offset 0x1823ddaf0
		Virtual Method Slot: 5
