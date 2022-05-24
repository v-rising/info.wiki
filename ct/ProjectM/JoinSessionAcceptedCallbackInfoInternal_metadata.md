Type: Epic.OnlineServices.Sessions.JoinSessionAcceptedCallbackInfoInternal:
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

	Field: m_UiEventId
		Type: System.UInt64
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x02439F70
		Ram Offset 0x18243b170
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
		File Offset 0x02439FE0
		Ram Offset 0x18243b1e0
		Virtual Method Slot: 65535

	Method: get_UiEventId:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535
