Type: Epic.OnlineServices.Platform.InitializeThreadAffinityInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_NetworkWork
		Type: System.UInt64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_StorageIo
		Type: System.UInt64
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_WebSocketIo
		Type: System.UInt64
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_P2PIo
		Type: System.UInt64
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_HttpRequestIo
		Type: System.UInt64
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_NetworkWork:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 65535

	Method: set_NetworkWork:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCA7D0
		Ram Offset 0x181dcb9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_StorageIo:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: set_StorageIo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010395A0
		Ram Offset 0x18103a7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_WebSocketIo:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_WebSocketIo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203BF60
		Ram Offset 0x18203d160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_P2PIo:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_P2PIo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD82D0
		Ram Offset 0x181dd94d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_HttpRequestIo:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_HttpRequestIo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD82E0
		Ram Offset 0x181dd94e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02963760
		Ram Offset 0x182964960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Platform.InitializeThreadAffinity
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029637A0
		Ram Offset 0x1829649a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5
