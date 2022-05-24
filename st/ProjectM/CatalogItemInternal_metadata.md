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
		File Offset 0x049AC6C0
		Ram Offset 0x1849ad2c0
		Virtual Method Slot: 65535

	Method: set_CatalogNamespace:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ACA40
		Ram Offset 0x1849ad640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049AC880
		Ram Offset 0x1849ad480
		Virtual Method Slot: 65535

	Method: set_Id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ACC00
		Ram Offset 0x1849ad800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_EntitlementName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049AC810
		Ram Offset 0x1849ad410
		Virtual Method Slot: 65535

	Method: set_EntitlementName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ACB90
		Ram Offset 0x1849ad790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_TitleText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049AC9D0
		Ram Offset 0x1849ad5d0
		Virtual Method Slot: 65535

	Method: set_TitleText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ACD50
		Ram Offset 0x1849ad950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DescriptionText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049AC730
		Ram Offset 0x1849ad330
		Virtual Method Slot: 65535

	Method: set_DescriptionText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ACAB0
		Ram Offset 0x1849ad6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LongDescriptionText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049AC8F0
		Ram Offset 0x1849ad4f0
		Virtual Method Slot: 65535

	Method: set_LongDescriptionText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ACC70
		Ram Offset 0x1849ad870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_TechnicalDetailsText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049AC960
		Ram Offset 0x1849ad560
		Virtual Method Slot: 65535

	Method: set_TechnicalDetailsText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ACCE0
		Ram Offset 0x1849ad8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DeveloperText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049AC7A0
		Ram Offset 0x1849ad3a0
		Virtual Method Slot: 65535

	Method: set_DeveloperText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049ACB20
		Ram Offset 0x1849ad720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ItemType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Ecom.EcomItemType
		File Offset 0x006138D0
		Ram Offset 0x1806144d0
		Virtual Method Slot: 65535

	Method: set_ItemType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019FFF60
		Ram Offset 0x181a00b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Ecom.EcomItemType
			Default Value: 
	Method: get_EntitlementEndTimestamp:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x0010D690
		Ram Offset 0x18010e290
		Virtual Method Slot: 65535

	Method: set_EntitlementEndTimestamp:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0242D530
		Ram Offset 0x18242e130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AC400
		Ram Offset 0x1849ad000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.CatalogItem
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AC370
		Ram Offset 0x1849acf70
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AC2C0
		Ram Offset 0x1849acec0
		Virtual Method Slot: 5
