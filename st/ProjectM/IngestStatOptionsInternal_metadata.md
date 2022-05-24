Type: Epic.OnlineServices.Stats.IngestStatOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Stats
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_StatsCount
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_TargetUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD15B0
		Ram Offset 0x184ad21b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_Stats:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD1620
		Ram Offset 0x184ad2220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Stats.IngestData[]
			Default Value: 
	Method: set_TargetUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD16B0
		Ram Offset 0x184ad22b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD14C0
		Ram Offset 0x184ad20c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Stats.IngestStatOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD1430
		Ram Offset 0x184ad2030
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD13B0
		Ram Offset 0x184ad1fb0
		Virtual Method Slot: 5
