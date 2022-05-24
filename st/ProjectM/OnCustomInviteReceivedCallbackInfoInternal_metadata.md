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
		File Offset 0x04D221F0
		Ram Offset 0x184d22df0
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: get_TargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04D223C0
		Ram Offset 0x184d22fc0
		Virtual Method Slot: 65535

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04D222D0
		Ram Offset 0x184d22ed0
		Virtual Method Slot: 65535

	Method: get_CustomInviteId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04D22260
		Ram Offset 0x184d22e60
		Virtual Method Slot: 65535

	Method: get_Payload:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04D22350
		Ram Offset 0x184d22f50
		Virtual Method Slot: 65535
