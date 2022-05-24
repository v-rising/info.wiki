Type: Epic.OnlineServices.Stats.StatsInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: CopystatbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopystatbynameApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetstatcountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetstatscountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: IngestdataApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: IngeststatApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: MaxIngestStats
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3000

	Static Field: MaxQueryStats
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1000

	Static Field: QuerystatsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: StatApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: TimeUndefined
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: -1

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
	Method: CopyStatByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02C0A0F0
		Ram Offset 0x182c0b2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Stats.CopyStatByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outStat
			Type: Epic.OnlineServices.Stats.Stat
			Default Value: 
	Method: CopyStatByName:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02C0A1F0
		Ram Offset 0x182c0b3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Stats.CopyStatByNameOptions
			Default Value: 
		Parameter 1:
			Name: outStat
			Type: Epic.OnlineServices.Stats.Stat
			Default Value: 
	Method: GetStatsCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x02C0A2F0
		Ram Offset 0x182c0b4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Stats.GetStatCountOptions
			Default Value: 
	Method: IngestStat:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C0A3A0
		Ram Offset 0x182c0b5a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Stats.IngestStatOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Stats.OnIngestStatCompleteCallback
			Default Value: 
	Method: QueryStats:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C0A620
		Ram Offset 0x182c0b820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Stats.QueryStatsOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Stats.OnQueryStatsCompleteCallback
			Default Value: 
	Method: OnIngestStatCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02C0A4E0
		Ram Offset 0x182c0b6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryStatsCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02C0A580
		Ram Offset 0x182c0b780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 