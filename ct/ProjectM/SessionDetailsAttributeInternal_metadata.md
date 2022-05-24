Type: Epic.OnlineServices.Sessions.SessionDetailsAttributeInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Data
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_AdvertisementType
		Type: Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_Data:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.AttributeData
		File Offset 0x02125310
		Ram Offset 0x182126510
		Virtual Method Slot: 65535

	Method: set_Data:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02125390
		Ram Offset 0x182126590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.AttributeData
			Default Value: 
	Method: get_AdvertisementType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_AdvertisementType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02125230
		Ram Offset 0x182126430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.SessionDetailsAttribute
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02125270
		Ram Offset 0x182126470
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021251D0
		Ram Offset 0x1821263d0
		Virtual Method Slot: 5
