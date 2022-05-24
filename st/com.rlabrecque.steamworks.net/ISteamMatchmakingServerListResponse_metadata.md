Type: Steamworks.ISteamMatchmakingServerListResponse:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Steamworks.ISteamMatchmakingServerListResponse/ServerResponded
		Steamworks.ISteamMatchmakingServerListResponse/ServerFailedToRespond
		Steamworks.ISteamMatchmakingServerListResponse/RefreshComplete
		Steamworks.ISteamMatchmakingServerListResponse/InternalServerResponded
		Steamworks.ISteamMatchmakingServerListResponse/InternalServerFailedToRespond
		Steamworks.ISteamMatchmakingServerListResponse/InternalRefreshComplete
		Steamworks.ISteamMatchmakingServerListResponse/VTable

	Static Field: m_ServerResponded
		Type: Steamworks.ISteamMatchmakingServerListResponse/ServerResponded
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: m_ServerFailedToRespond
		Type: Steamworks.ISteamMatchmakingServerListResponse/ServerFailedToRespond
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_VTable
		Type: Steamworks.ISteamMatchmakingServerListResponse/VTable
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: m_RefreshComplete
		Type: Steamworks.ISteamMatchmakingServerListResponse/RefreshComplete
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
		File Offset 0x03753DA0
		Ram Offset 0x1837549a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onServerResponded
			Type: Steamworks.ISteamMatchmakingServerListResponse/ServerResponded
			Default Value: 
		Parameter 1:
			Name: onServerFailedToRespond
			Type: Steamworks.ISteamMatchmakingServerListResponse/ServerFailedToRespond
			Default Value: 
		Parameter 2:
			Name: onRefreshComplete
			Type: Steamworks.ISteamMatchmakingServerListResponse/RefreshComplete
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03753A80
		Ram Offset 0x183754680
		Virtual Method Slot: 1

	Method: InternalOnServerResponded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03753CE0
		Ram Offset 0x1837548e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: thisptr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
		Parameter 2:
			Name: iServer
			Type: System.Int32
			Default Value: 
	Method: InternalOnServerFailedToRespond:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03753C20
		Ram Offset 0x183754820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: thisptr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
		Parameter 2:
			Name: iServer
			Type: System.Int32
			Default Value: 
	Method: InternalOnRefreshComplete:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03753B60
		Ram Offset 0x183754760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: thisptr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
		Parameter 2:
			Name: response
			Type: Steamworks.EMatchMakingServerResponse
			Default Value: 
	Method: op_Explicit:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x03752A20
		Ram Offset 0x183753620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: that
			Type: Steamworks.ISteamMatchmakingServerListResponse
			Default Value: 