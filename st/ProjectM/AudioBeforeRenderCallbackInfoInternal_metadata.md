Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfoInternal:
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

	Field: m_Buffer
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ParticipantId
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x0493E050
		Ram Offset 0x18493ec50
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
		File Offset 0x0493E0C0
		Ram Offset 0x18493ecc0
		Virtual Method Slot: 65535

	Method: get_RoomName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0493E1C0
		Ram Offset 0x18493edc0
		Virtual Method Slot: 65535

	Method: get_Buffer:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTCAudio.AudioBuffer
		File Offset 0x0493DFD0
		Ram Offset 0x18493ebd0
		Virtual Method Slot: 65535

	Method: get_ParticipantId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x0493E140
		Ram Offset 0x18493ed40
		Virtual Method Slot: 65535
