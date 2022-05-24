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
		File Offset 0x02129BE0
		Ram Offset 0x18212ade0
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
		File Offset 0x02129CD0
		Ram Offset 0x18212aed0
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
		File Offset 0x02129E20
		Ram Offset 0x18212b020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionSearchGetSearchResultCountOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02129F70
		Ram Offset 0x18212b170
		Virtual Method Slot: 65535

	Method: RemoveParameter:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02129F80
		Ram Offset 0x18212b180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionSearchRemoveParameterOptions
			Default Value: 
	Method: SetMaxResults:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0212A030
		Ram Offset 0x18212b230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionSearchSetMaxResultsOptions
			Default Value: 
	Method: SetParameter:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0212A0E0
		Ram Offset 0x18212b2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionSearchSetParameterOptions
			Default Value: 
	Method: SetSessionId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0212A190
		Ram Offset 0x18212b390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionSearchSetSessionIdOptions
			Default Value: 
	Method: SetTargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0212A240
		Ram Offset 0x18212b440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionSearchSetTargetUserIdOptions
			Default Value: 
	Method: OnFindCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02129ED0
		Ram Offset 0x18212b0d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 