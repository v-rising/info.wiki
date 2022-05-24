Type: Epic.OnlineServices.Ecom.KeyImageInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Type
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Url
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_Width
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_Height
		Type: System.UInt32
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: get_Type:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0243C950
		Ram Offset 0x18243db50
		Virtual Method Slot: 65535

	Method: set_Type:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243CA30
		Ram Offset 0x18243dc30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Url:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0243C9C0
		Ram Offset 0x18243dbc0
		Virtual Method Slot: 65535

	Method: set_Url:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243CAA0
		Ram Offset 0x18243dca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Width:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: set_Width:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_Height:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00D37F80
		Ram Offset 0x180d39180
		Virtual Method Slot: 65535

	Method: set_Height:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FF6BE0
		Ram Offset 0x180ff7de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243C7D0
		Ram Offset 0x18243d9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.KeyImageInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243C8C0
		Ram Offset 0x18243dac0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243C760
		Ram Offset 0x18243d960
		Virtual Method Slot: 5
