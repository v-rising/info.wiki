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
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 65535

	Method: set_NetworkWork:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_StorageIo:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_StorageIo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x004AC520
		Ram Offset 0x1804ad120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_WebSocketIo:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_WebSocketIo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A1F020
		Ram Offset 0x181a1fc20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_P2PIo:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_P2PIo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0195F720
		Ram Offset 0x181960320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_HttpRequestIo:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_HttpRequestIo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479BBB0
		Ram Offset 0x18479c7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD3F60
		Ram Offset 0x184ad4b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Platform.InitializeThreadAffinity
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD3FA0
		Ram Offset 0x184ad4ba0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5
