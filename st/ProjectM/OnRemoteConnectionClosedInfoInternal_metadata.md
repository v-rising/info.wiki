Type: Epic.OnlineServices.P2P.OnRemoteConnectionClosedInfoInternal:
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

	Field: m_Reason
		Type: Epic.OnlineServices.P2P.ConnectionClosedReason
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x01A246B0
		Ram Offset 0x181a252b0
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
		File Offset 0x01A24720
		Ram Offset 0x181a25320
		Virtual Method Slot: 65535

	Method: get_RemoteUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x01A247A0
		Ram Offset 0x181a253a0
		Virtual Method Slot: 65535

	Method: get_SocketId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.P2P.SocketId
		File Offset 0x01A24820
		Ram Offset 0x181a25420
		Virtual Method Slot: 65535

	Method: get_Reason:
		Accessibility: Public
		Return Type: Epic.OnlineServices.P2P.ConnectionClosedReason
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535
