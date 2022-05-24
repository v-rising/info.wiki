Type: Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ClientHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ClientAuthStatus
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAuthStatus
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x04D21540
		Ram Offset 0x184d22140
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: get_ClientHandle:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 65535

	Method: get_ClientAuthStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAuthStatus
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535
