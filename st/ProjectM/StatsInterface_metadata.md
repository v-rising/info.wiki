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
	Method: CopyStatByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B9D210
		Ram Offset 0x184b9de10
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
		File Offset 0x04B9D310
		Ram Offset 0x184b9df10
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
		File Offset 0x04B9D410
		Ram Offset 0x184b9e010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Stats.GetStatCountOptions
			Default Value: 
	Method: IngestStat:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9D4C0
		Ram Offset 0x184b9e0c0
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
		File Offset 0x04B9D740
		Ram Offset 0x184b9e340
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
		File Offset 0x04B9D600
		Ram Offset 0x184b9e200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryStatsCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04B9D6A0
		Ram Offset 0x184b9e2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 