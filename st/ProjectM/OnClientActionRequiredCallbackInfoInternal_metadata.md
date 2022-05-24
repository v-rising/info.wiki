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
		File Offset 0x04D21020
		Ram Offset 0x184d21c20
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

	Method: get_ClientAction:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAction
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: get_ActionReasonCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientActionReason
		File Offset 0x0022CC70
		Ram Offset 0x18022d870
		Virtual Method Slot: 65535

	Method: get_ActionReasonDetailsString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04D20FB0
		Ram Offset 0x184d21bb0
		Virtual Method Slot: 65535
