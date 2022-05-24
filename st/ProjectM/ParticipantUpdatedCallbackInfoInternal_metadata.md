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
		File Offset 0x04B63480
		Ram Offset 0x184b64080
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
		File Offset 0x04B634F0
		Ram Offset 0x184b640f0
		Virtual Method Slot: 65535

	Method: get_RoomName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04B635F0
		Ram Offset 0x184b641f0
		Virtual Method Slot: 65535

	Method: get_ParticipantId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04B63570
		Ram Offset 0x184b64170
		Virtual Method Slot: 65535

	Method: get_Speaking:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B63660
		Ram Offset 0x184b64260
		Virtual Method Slot: 65535

	Method: get_AudioStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTCAudio.RTCAudioStatus
		File Offset 0x012E6010
		Ram Offset 0x1812e6c10
		Virtual Method Slot: 65535
