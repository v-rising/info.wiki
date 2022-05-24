Type: Epic.OnlineServices.Sessions.SessionDetails:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: SessiondetailsAttributeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessiondetailsCopyinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessiondetailsCopysessionattributebyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessiondetailsCopysessionattributebykeyApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessiondetailsGetsessionattributecountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessiondetailsInfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessiondetailsSettingsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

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
		File Offset 0x02126B90
		Ram Offset 0x182127d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionDetailsCopyInfoOptions
			Default Value: 
		Parameter 1:
			Name: outSessionInfo
			Type: Epic.OnlineServices.Sessions.SessionDetailsInfo
			Default Value: 
	Method: CopySessionAttributeByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02126C90
		Ram Offset 0x182127e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionDetailsCopySessionAttributeByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outSessionAttribute
			Type: Epic.OnlineServices.Sessions.SessionDetailsAttribute
			Default Value: 
	Method: CopySessionAttributeByKey:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02126D90
		Ram Offset 0x182127f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionDetailsCopySessionAttributeByKeyOptions
			Default Value: 
		Parameter 1:
			Name: outSessionAttribute
			Type: Epic.OnlineServices.Sessions.SessionDetailsAttribute
			Default Value: 
	Method: GetSessionAttributeCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x02126E90
		Ram Offset 0x182128090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionDetailsGetSessionAttributeCountOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02126F40
		Ram Offset 0x182128140
		Virtual Method Slot: 65535
