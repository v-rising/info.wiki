Type: Epic.OnlineServices.Sessions.ActiveSession:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: ActivesessionCopyinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ActivesessionGetregisteredplayerbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ActivesessionGetregisteredplayercountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ActivesessionInfoApiLatest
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
	Method: CopyInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0494D250
		Ram Offset 0x18494de50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.ActiveSessionCopyInfoOptions
			Default Value: 
		Parameter 1:
			Name: outActiveSessionInfo
			Type: Epic.OnlineServices.Sessions.ActiveSessionInfo
			Default Value: 
	Method: GetRegisteredPlayerByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x0494D350
		Ram Offset 0x18494df50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.ActiveSessionGetRegisteredPlayerByIndexOptions
			Default Value: 
	Method: GetRegisteredPlayerCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0494D430
		Ram Offset 0x18494e030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.ActiveSessionGetRegisteredPlayerCountOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0494D4E0
		Ram Offset 0x18494e0e0
		Virtual Method Slot: 65535
