Type: Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_SessionAttribute
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_AdvertisementType
		Type: Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_SessionAttribute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02127C20
		Ram Offset 0x182128e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.AttributeData
			Default Value: 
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
		File Offset 0x02127B40
		Ram Offset 0x182128d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02127B80
		Ram Offset 0x182128d80
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02127AE0
		Ram Offset 0x182128ce0
		Virtual Method Slot: 5
