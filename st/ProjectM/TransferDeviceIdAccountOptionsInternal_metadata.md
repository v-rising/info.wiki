Type: Epic.OnlineServices.Connect.TransferDeviceIdAccountOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_PrimaryLocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_LocalDeviceUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ProductUserIdToPreserve
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_PrimaryLocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04781D60
		Ram Offset 0x184782960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_LocalDeviceUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04781CF0
		Ram Offset 0x1847828f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_ProductUserIdToPreserve:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04781DD0
		Ram Offset 0x1847829d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04781BC0
		Ram Offset 0x1847827c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Connect.TransferDeviceIdAccountOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04781B30
		Ram Offset 0x184782730
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04781AB0
		Ram Offset 0x1847826b0
		Virtual Method Slot: 5
