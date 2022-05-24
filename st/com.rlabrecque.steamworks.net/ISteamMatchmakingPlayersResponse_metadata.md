Type: Steamworks.ISteamMatchmakingPlayersResponse:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Steamworks.ISteamMatchmakingPlayersResponse/AddPlayerToList
		Steamworks.ISteamMatchmakingPlayersResponse/PlayersFailedToRespond
		Steamworks.ISteamMatchmakingPlayersResponse/PlayersRefreshComplete
		Steamworks.ISteamMatchmakingPlayersResponse/InternalAddPlayerToList
		Steamworks.ISteamMatchmakingPlayersResponse/InternalPlayersFailedToRespond
		Steamworks.ISteamMatchmakingPlayersResponse/InternalPlayersRefreshComplete
		Steamworks.ISteamMatchmakingPlayersResponse/VTable

	Static Field: m_AddPlayerToList
		Type: Steamworks.ISteamMatchmakingPlayersResponse/AddPlayerToList
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: m_PlayersFailedToRespond
		Type: Steamworks.ISteamMatchmakingPlayersResponse/PlayersFailedToRespond
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_VTable
		Type: Steamworks.ISteamMatchmakingPlayersResponse/VTable
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: m_PlayersRefreshComplete
		Type: Steamworks.ISteamMatchmakingPlayersResponse/PlayersRefreshComplete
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
		File Offset 0x03752F30
		Ram Offset 0x183753b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onAddPlayerToList
			Type: Steamworks.ISteamMatchmakingPlayersResponse/AddPlayerToList
			Default Value: 
		Parameter 1:
			Name: onPlayersFailedToRespond
			Type: Steamworks.ISteamMatchmakingPlayersResponse/PlayersFailedToRespond
			Default Value: 
		Parameter 2:
			Name: onPlayersRefreshComplete
			Type: Steamworks.ISteamMatchmakingPlayersResponse/PlayersRefreshComplete
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03752A40
		Ram Offset 0x183753640
		Virtual Method Slot: 1

	Method: InternalOnAddPlayerToList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03752B20
		Ram Offset 0x183753720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: thisptr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pchName
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: nScore
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: flTimePlayed
			Type: System.Single
			Default Value: 
	Method: InternalOnPlayersFailedToRespond:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03752BB0
		Ram Offset 0x1837537b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: thisptr
			Type: System.IntPtr
			Default Value: 
	Method: InternalOnPlayersRefreshComplete:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03752D70
		Ram Offset 0x183753970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: thisptr
			Type: System.IntPtr
			Default Value: 