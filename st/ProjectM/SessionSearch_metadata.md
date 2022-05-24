Type: Epic.OnlineServices.Sessions.SessionSearch:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: SessionsearchCopysearchresultbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessionsearchFindApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: SessionsearchGetsearchresultcountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessionsearchRemoveparameterApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessionsearchSetmaxsearchresultsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessionsearchSetparameterApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessionsearchSetsessionidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessionsearchSettargetuseridApiLatest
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
		File Offset 0x048D07D0
		Ram Offset 0x1848d13d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionSearchCopySearchResultByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outSessionHandle
			Type: Epic.OnlineServices.Sessions.SessionDetails
			Default Value: 
	Method: Find:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D08C0
		Ram Offset 0x1848d14c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionSearchFindOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.SessionSearchOnFindCallback
			Default Value: 
	Method: GetSearchResultCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x048D0A10
		Ram Offset 0x1848d1610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionSearchGetSearchResultCountOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D0B60
		Ram Offset 0x1848d1760
		Virtual Method Slot: 65535

	Method: RemoveParameter:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048D0B70
		Ram Offset 0x1848d1770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionSearchRemoveParameterOptions
			Default Value: 
	Method: SetMaxResults:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048D0C20
		Ram Offset 0x1848d1820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionSearchSetMaxResultsOptions
			Default Value: 
	Method: SetParameter:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048D0CD0
		Ram Offset 0x1848d18d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionSearchSetParameterOptions
			Default Value: 
	Method: SetSessionId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048D0D80
		Ram Offset 0x1848d1980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionSearchSetSessionIdOptions
			Default Value: 
	Method: SetTargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048D0E30
		Ram Offset 0x1848d1a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionSearchSetTargetUserIdOptions
			Default Value: 
	Method: OnFindCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048D0AC0
		Ram Offset 0x1848d16c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 