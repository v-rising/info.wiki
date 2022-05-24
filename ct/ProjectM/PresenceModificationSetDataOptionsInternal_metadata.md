Type: Epic.OnlineServices.Presence.PresenceModificationSetDataOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_RecordsCount
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_Records
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: set_Records:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203E6C0
		Ram Offset 0x18203f8c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Presence.DataRecord[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203E610
		Ram Offset 0x18203f810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Presence.PresenceModificationSetDataOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203E630
		Ram Offset 0x18203f830
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203E5B0
		Ram Offset 0x18203f7b0
		Virtual Method Slot: 5
