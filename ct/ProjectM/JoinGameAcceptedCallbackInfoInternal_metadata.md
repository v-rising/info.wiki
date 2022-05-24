Type: Epic.OnlineServices.Presence.JoinGameAcceptedCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_JoinInfo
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

	Field: m_UiEventId
		Type: System.UInt64
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x0296BD30
		Ram Offset 0x18296cf30
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 4

	Method: get_JoinInfo:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0296BDA0
		Ram Offset 0x18296cfa0
		Virtual Method Slot: 65535

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x0296BE10
		Ram Offset 0x18296d010
		Virtual Method Slot: 65535

	Method: get_TargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x0296BE90
		Ram Offset 0x18296d090
		Virtual Method Slot: 65535

	Method: get_UiEventId:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535
