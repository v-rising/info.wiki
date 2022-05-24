Type: Epic.OnlineServices.P2P.SocketIdInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_SocketName
		Type: System.Byte[]
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_SocketName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x047E1B10
		Ram Offset 0x1847e2710
		Virtual Method Slot: 65535

	Method: set_SocketName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047E1B80
		Ram Offset 0x1847e2780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047E1A00
		Ram Offset 0x1847e2600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.P2P.SocketId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047E1A80
		Ram Offset 0x1847e2680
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
