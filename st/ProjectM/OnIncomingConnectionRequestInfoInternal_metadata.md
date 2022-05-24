Type: Epic.OnlineServices.P2P.OnIncomingConnectionRequestInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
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

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x01A1E480
		Ram Offset 0x181a1f080
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x01A1E4F0
		Ram Offset 0x181a1f0f0
		Virtual Method Slot: 65535

	Method: get_RemoteUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x01A1E570
		Ram Offset 0x181a1f170
		Virtual Method Slot: 65535

	Method: get_SocketId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.P2P.SocketId
		File Offset 0x01A1E5F0
		Ram Offset 0x181a1f1f0
		Virtual Method Slot: 65535
