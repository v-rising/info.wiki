Type: Epic.OnlineServices.Lobby.LobbySearch:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: LobbysearchCopysearchresultbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbysearchFindApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbysearchGetsearchresultcountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbysearchRemoveparameterApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbysearchSetlobbyidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbysearchSetmaxresultsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbysearchSetparameterApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbysearchSettargetuseridApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3B0
		Ram Offset 0x181dbe5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: CopySearchResultByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02EEE780
		Ram Offset 0x182eef980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbySearchCopySearchResultByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outLobbyDetailsHandle
			Type: Epic.OnlineServices.Lobby.LobbyDetails
			Default Value: 
	Method: Find:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EEE870
		Ram Offset 0x182eefa70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbySearchFindOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Lobby.LobbySearchOnFindCallback
			Default Value: 
	Method: GetSearchResultCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x02EEEA40
		Ram Offset 0x182eefc40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbySearchGetSearchResultCountOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EEEB90
		Ram Offset 0x182eefd90
		Virtual Method Slot: 65535

	Method: RemoveParameter:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02EEEBA0
		Ram Offset 0x182eefda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbySearchRemoveParameterOptions
			Default Value: 
	Method: SetLobbyId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02EEEC50
		Ram Offset 0x182eefe50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbySearchSetLobbyIdOptions
			Default Value: 
	Method: SetMaxResults:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02EEED00
		Ram Offset 0x182eeff00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbySearchSetMaxResultsOptions
			Default Value: 
	Method: SetParameter:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02EEEDB0
		Ram Offset 0x182eeffb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbySearchSetParameterOptions
			Default Value: 
	Method: SetTargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02EEEE60
		Ram Offset 0x182ef0060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbySearchSetTargetUserIdOptions
			Default Value: 
	Method: OnFindCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02EEEAF0
		Ram Offset 0x182eefcf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 