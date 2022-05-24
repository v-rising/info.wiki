Type: Epic.OnlineServices.P2P.ClearPacketQueueOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_RemoteUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_SocketId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B9E30
		Ram Offset 0x1849baa30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_RemoteUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B9EA0
		Ram Offset 0x1849baaa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_SocketId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B9F10
		Ram Offset 0x1849bab10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.P2P.SocketId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B9CB0
		Ram Offset 0x1849ba8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.P2P.ClearPacketQueueOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B9DA0
		Ram Offset 0x1849ba9a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B9C30
		Ram Offset 0x1849ba830
		Virtual Method Slot: 5
