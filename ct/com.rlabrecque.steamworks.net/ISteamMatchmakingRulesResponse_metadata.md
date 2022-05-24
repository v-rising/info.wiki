Type: Steamworks.ISteamMatchmakingRulesResponse:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Steamworks.ISteamMatchmakingRulesResponse/RulesResponded
		Steamworks.ISteamMatchmakingRulesResponse/RulesFailedToRespond
		Steamworks.ISteamMatchmakingRulesResponse/RulesRefreshComplete
		Steamworks.ISteamMatchmakingRulesResponse/InternalRulesResponded
		Steamworks.ISteamMatchmakingRulesResponse/InternalRulesFailedToRespond
		Steamworks.ISteamMatchmakingRulesResponse/InternalRulesRefreshComplete
		Steamworks.ISteamMatchmakingRulesResponse/VTable

	Static Field: m_RulesResponded
		Type: Steamworks.ISteamMatchmakingRulesResponse/RulesResponded
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: m_RulesFailedToRespond
		Type: Steamworks.ISteamMatchmakingRulesResponse/RulesFailedToRespond
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_VTable
		Type: Steamworks.ISteamMatchmakingRulesResponse/VTable
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: m_RulesRefreshComplete
		Type: Steamworks.ISteamMatchmakingRulesResponse/RulesRefreshComplete
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_pVTable
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_pGCHandle
		Type: System.Runtime.InteropServices.GCHandle
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F0E6C0
		Ram Offset 0x184f0f8c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onRulesResponded
			Type: Steamworks.ISteamMatchmakingRulesResponse/RulesResponded
			Default Value: 
		Parameter 1:
			Name: onRulesFailedToRespond
			Type: Steamworks.ISteamMatchmakingRulesResponse/RulesFailedToRespond
			Default Value: 
		Parameter 2:
			Name: onRulesRefreshComplete
			Type: Steamworks.ISteamMatchmakingRulesResponse/RulesRefreshComplete
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F0E1D0
		Ram Offset 0x184f0f3d0
		Virtual Method Slot: 1

	Method: InternalOnRulesResponded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F0E630
		Ram Offset 0x184f0f830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: thisptr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pchRule
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: pchValue
			Type: System.IntPtr
			Default Value: 
	Method: InternalOnRulesFailedToRespond:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F0E2B0
		Ram Offset 0x184f0f4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: thisptr
			Type: System.IntPtr
			Default Value: 
	Method: InternalOnRulesRefreshComplete:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F0E470
		Ram Offset 0x184f0f670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: thisptr
			Type: System.IntPtr
			Default Value: 
	Method: op_Explicit:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F0D990
		Ram Offset 0x184f0eb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: that
			Type: Steamworks.ISteamMatchmakingRulesResponse
			Default Value: 