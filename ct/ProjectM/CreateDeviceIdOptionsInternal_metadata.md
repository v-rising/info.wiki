Type: Epic.OnlineServices.Connect.CreateDeviceIdOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_DeviceModel
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: set_DeviceModel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02488700
		Ram Offset 0x182489900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02488600
		Ram Offset 0x182489800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Connect.CreateDeviceIdOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02488670
		Ram Offset 0x182489870
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024885A0
		Ram Offset 0x1824897a0
		Virtual Method Slot: 5
