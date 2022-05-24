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
		File Offset 0x048CD910
		Ram Offset 0x1848ce510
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
		File Offset 0x048CDA10
		Ram Offset 0x1848ce610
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
		File Offset 0x048CDB10
		Ram Offset 0x1848ce710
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
		File Offset 0x048CDC10
		Ram Offset 0x1848ce810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionDetailsGetSessionAttributeCountOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CDCC0
		Ram Offset 0x1848ce8c0
		Virtual Method Slot: 65535
