Type: Epic.OnlineServices.RTCAudio.AudioInputStateCallbackInfoInternal:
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

	Field: m_Status
		Type: Epic.OnlineServices.RTCAudio.RTCAudioInputStatus
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x022D91D0
		Ram Offset 0x1822da3d0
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
		File Offset 0x022D9240
		Ram Offset 0x1822da440
		Virtual Method Slot: 65535

	Method: get_RoomName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022D92C0
		Ram Offset 0x1822da4c0
		Virtual Method Slot: 65535

	Method: get_Status:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTCAudio.RTCAudioInputStatus
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535
