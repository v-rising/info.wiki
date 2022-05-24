Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_TargetUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_CustomInviteId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_Payload
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x036553D0
		Ram Offset 0x1836565d0
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 4

	Method: get_TargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x036555A0
		Ram Offset 0x1836567a0
		Virtual Method Slot: 65535

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x036554B0
		Ram Offset 0x1836566b0
		Virtual Method Slot: 65535

	Method: get_CustomInviteId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03655440
		Ram Offset 0x183656640
		Virtual Method Slot: 65535

	Method: get_Payload:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03655530
		Ram Offset 0x183656730
		Virtual Method Slot: 65535
