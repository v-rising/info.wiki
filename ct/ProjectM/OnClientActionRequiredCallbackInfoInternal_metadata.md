Type: Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfoInternal:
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

	Field: m_ClientAction
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAction
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ActionReasonCode
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientActionReason
		Offset in Defining Type: 0x14
		Has Default: False

	Field: m_ActionReasonDetailsString
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x03654200
		Ram Offset 0x183655400
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 4

	Method: get_ClientHandle:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 65535

	Method: get_ClientAction:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAction
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: get_ActionReasonCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientActionReason
		File Offset 0x00C71F00
		Ram Offset 0x180c73100
		Virtual Method Slot: 65535

	Method: get_ActionReasonDetailsString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03654190
		Ram Offset 0x183655390
		Virtual Method Slot: 65535
