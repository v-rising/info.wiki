Type: Epic.OnlineServices.Sessions.SessionInviteAcceptedCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_SessionId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_TargetUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_InviteId
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x02126F50
		Ram Offset 0x182128150
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 4

	Method: get_SessionId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x021270B0
		Ram Offset 0x1821282b0
		Virtual Method Slot: 65535

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x02127030
		Ram Offset 0x182128230
		Virtual Method Slot: 65535

	Method: get_TargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x02127120
		Ram Offset 0x182128320
		Virtual Method Slot: 65535

	Method: get_InviteId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02126FC0
		Ram Offset 0x1821281c0
		Virtual Method Slot: 65535
