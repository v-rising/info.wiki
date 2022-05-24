Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfoInternal:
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

	Field: m_RoomName
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ParticipantId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_Speaking
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_AudioStatus
		Type: Epic.OnlineServices.RTCAudio.RTCAudioStatus
		Offset in Defining Type: 0x24
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x02AC2CC0
		Ram Offset 0x182ac3ec0
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 4

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x02AC2D30
		Ram Offset 0x182ac3f30
		Virtual Method Slot: 65535

	Method: get_RoomName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02AC2E30
		Ram Offset 0x182ac4030
		Virtual Method Slot: 65535

	Method: get_ParticipantId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x02AC2DB0
		Ram Offset 0x182ac3fb0
		Virtual Method Slot: 65535

	Method: get_Speaking:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02AC2EA0
		Ram Offset 0x182ac40a0
		Virtual Method Slot: 65535

	Method: get_AudioStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTCAudio.RTCAudioStatus
		File Offset 0x00DBDC70
		Ram Offset 0x180dbee70
		Virtual Method Slot: 65535
