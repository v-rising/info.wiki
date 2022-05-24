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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047815B0
		Ram Offset 0x1847821b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: CopySearchResultByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04C19B40
		Ram Offset 0x184c1a740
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
		File Offset 0x04C19C30
		Ram Offset 0x184c1a830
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
		File Offset 0x04C19E00
		Ram Offset 0x184c1aa00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbySearchGetSearchResultCountOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C19F50
		Ram Offset 0x184c1ab50
		Virtual Method Slot: 65535

	Method: RemoveParameter:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04C19F60
		Ram Offset 0x184c1ab60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbySearchRemoveParameterOptions
			Default Value: 
	Method: SetLobbyId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04C1A010
		Ram Offset 0x184c1ac10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbySearchSetLobbyIdOptions
			Default Value: 
	Method: SetMaxResults:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04C1A0C0
		Ram Offset 0x184c1acc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbySearchSetMaxResultsOptions
			Default Value: 
	Method: SetParameter:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04C1A170
		Ram Offset 0x184c1ad70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbySearchSetParameterOptions
			Default Value: 
	Method: SetTargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04C1A220
		Ram Offset 0x184c1ae20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbySearchSetTargetUserIdOptions
			Default Value: 
	Method: OnFindCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04C19EB0
		Ram Offset 0x184c1aab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 