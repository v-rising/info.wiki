Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ResultCode
		Type: Epic.OnlineServices.Result
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_RoomName
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ClientBaseUrl
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_QueryId
		Type: System.UInt32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_TokenCount
		Type: System.UInt32
		Offset in Defining Type: 0x24
		Has Default: False

	Method: get_ResultCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x00704770
		Ram Offset 0x180705370
		Virtual Method Slot: 65535

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x04AF4550
		Ram Offset 0x184af5150
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 4

	Method: get_RoomName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04AF45C0
		Ram Offset 0x184af51c0
		Virtual Method Slot: 65535

	Method: get_ClientBaseUrl:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04AF44E0
		Ram Offset 0x184af50e0
		Virtual Method Slot: 65535

	Method: get_QueryId:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: get_TokenCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x012E6010
		Ram Offset 0x1812e6c10
		Virtual Method Slot: 65535
