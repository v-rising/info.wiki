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
		File Offset 0x01DBDB60
		Ram Offset 0x181dbed60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_LocalDeviceUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBDAF0
		Ram Offset 0x181dbecf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_ProductUserIdToPreserve:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBDBD0
		Ram Offset 0x181dbedd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD9C0
		Ram Offset 0x181dbebc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Connect.TransferDeviceIdAccountOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD930
		Ram Offset 0x181dbeb30
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD8B0
		Ram Offset 0x181dbeab0
		Virtual Method Slot: 5
