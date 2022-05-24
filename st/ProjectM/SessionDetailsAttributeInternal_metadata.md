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
		File Offset 0x048CC0B0
		Ram Offset 0x1848cccb0
		Virtual Method Slot: 65535

	Method: set_Data:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CC130
		Ram Offset 0x1848ccd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.AttributeData
			Default Value: 
	Method: get_AdvertisementType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_AdvertisementType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CBFD0
		Ram Offset 0x1848ccbd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.SessionDetailsAttribute
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CC010
		Ram Offset 0x1848ccc10
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CBF70
		Ram Offset 0x1848ccb70
		Virtual Method Slot: 5
