Type: Steamworks.ISteamMatchmakingPingResponse:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Steamworks.ISteamMatchmakingPingResponse/ServerResponded
		Steamworks.ISteamMatchmakingPingResponse/ServerFailedToRespond
		Steamworks.ISteamMatchmakingPingResponse/InternalServerResponded
		Steamworks.ISteamMatchmakingPingResponse/InternalServerFailedToRespond
		Steamworks.ISteamMatchmakingPingResponse/VTable

	Static Field: m_ServerResponded
		Type: Steamworks.ISteamMatchmakingPingResponse/ServerResponded
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: m_ServerFailedToRespond
		Type: Steamworks.ISteamMatchmakingPingResponse/ServerFailedToRespond
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_VTable
		Type: Steamworks.ISteamMatchmakingPingResponse/VTable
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
		File Offset 0x04F0D6D0
		Ram Offset 0x184f0e8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onServerResponded
			Type: Steamworks.ISteamMatchmakingPingResponse/ServerResponded
			Default Value: 
		Parameter 1:
			Name: onServerFailedToRespond
			Type: Steamworks.ISteamMatchmakingPingResponse/ServerFailedToRespond
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F0D3D0
		Ram Offset 0x184f0e5d0
		Virtual Method Slot: 1

	Method: InternalOnServerResponded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F0D670
		Ram Offset 0x184f0e870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: thisptr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: server
			Type: Steamworks.gameserveritem_t
			Default Value: 
	Method: InternalOnServerFailedToRespond:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F0D4B0
		Ram Offset 0x184f0e6b0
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
			Type: Steamworks.ISteamMatchmakingPingResponse
			Default Value: 