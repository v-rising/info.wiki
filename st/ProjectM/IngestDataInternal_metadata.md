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
		File Offset 0x04AD0B70
		Ram Offset 0x184ad1770
		Virtual Method Slot: 65535

	Method: set_StatName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD0BE0
		Ram Offset 0x184ad17e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IngestAmount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_IngestAmount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD0A40
		Ram Offset 0x184ad1640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Stats.IngestData
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD0AE0
		Ram Offset 0x184ad16e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD09E0
		Ram Offset 0x184ad15e0
		Virtual Method Slot: 5
