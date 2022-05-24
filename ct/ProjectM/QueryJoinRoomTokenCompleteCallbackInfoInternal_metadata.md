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
		File Offset 0x00D2CE80
		Ram Offset 0x180d2e080
		Virtual Method Slot: 65535

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x028ECEE0
		Ram Offset 0x1828ee0e0
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 4

	Method: get_RoomName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x028ECF50
		Ram Offset 0x1828ee150
		Virtual Method Slot: 65535

	Method: get_ClientBaseUrl:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x028ECE70
		Ram Offset 0x1828ee070
		Virtual Method Slot: 65535

	Method: get_QueryId:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: get_TokenCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00DBDC70
		Ram Offset 0x180dbee70
		Virtual Method Slot: 65535
