Type: Epic.OnlineServices.CustomInvites.OnCustomInviteAcceptedCallbackInfoInternal:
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
		File Offset 0x03654D00
		Ram Offset 0x183655f00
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
		File Offset 0x03654ED0
		Ram Offset 0x1836560d0
		Virtual Method Slot: 65535

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x03654DE0
		Ram Offset 0x183655fe0
		Virtual Method Slot: 65535

	Method: get_CustomInviteId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03654D70
		Ram Offset 0x183655f70
		Virtual Method Slot: 65535

	Method: get_Payload:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03654E60
		Ram Offset 0x183656060
		Virtual Method Slot: 65535
