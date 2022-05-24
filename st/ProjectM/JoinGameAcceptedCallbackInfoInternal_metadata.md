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
		File Offset 0x04ADC530
		Ram Offset 0x184add130
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: get_JoinInfo:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04ADC5A0
		Ram Offset 0x184add1a0
		Virtual Method Slot: 65535

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x04ADC610
		Ram Offset 0x184add210
		Virtual Method Slot: 65535

	Method: get_TargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x04ADC690
		Ram Offset 0x184add290
		Virtual Method Slot: 65535

	Method: get_UiEventId:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535
