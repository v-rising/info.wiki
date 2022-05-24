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
		File Offset 0x04F0DEA0
		Ram Offset 0x184f0f0a0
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
		File Offset 0x04F0D9B0
		Ram Offset 0x184f0ebb0
		Virtual Method Slot: 1

	Method: InternalOnAddPlayerToList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F0DA90
		Ram Offset 0x184f0ec90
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
		File Offset 0x04F0DB20
		Ram Offset 0x184f0ed20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: thisptr
			Type: System.IntPtr
			Default Value: 
	Method: InternalOnPlayersRefreshComplete:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F0DCE0
		Ram Offset 0x184f0eee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: thisptr
			Type: System.IntPtr
			Default Value: 