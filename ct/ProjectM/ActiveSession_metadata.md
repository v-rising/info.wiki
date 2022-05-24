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
	Method: CopyInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022E8180
		Ram Offset 0x1822e9380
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
		File Offset 0x022E8280
		Ram Offset 0x1822e9480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.ActiveSessionGetRegisteredPlayerByIndexOptions
			Default Value: 
	Method: GetRegisteredPlayerCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x022E8360
		Ram Offset 0x1822e9560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.ActiveSessionGetRegisteredPlayerCountOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E8410
		Ram Offset 0x1822e9610
		Virtual Method Slot: 65535
