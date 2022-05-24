Type: Epic.OnlineServices.Stats.IngestDataInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_StatName
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_IngestAmount
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_StatName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02960370
		Ram Offset 0x182961570
		Virtual Method Slot: 65535

	Method: set_StatName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029603E0
		Ram Offset 0x1829615e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IngestAmount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_IngestAmount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02960240
		Ram Offset 0x182961440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Stats.IngestData
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029602E0
		Ram Offset 0x1829614e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029601E0
		Ram Offset 0x1829613e0
		Virtual Method Slot: 5
