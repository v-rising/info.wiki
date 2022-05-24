Type: Epic.OnlineServices.Presence.PresenceModificationDeleteDataOptionsInternal:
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
		File Offset 0x0203E520
		Ram Offset 0x18203f720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Presence.PresenceModificationDataRecordId[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203E470
		Ram Offset 0x18203f670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Presence.PresenceModificationDeleteDataOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203E490
		Ram Offset 0x18203f690
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203E410
		Ram Offset 0x18203f610
		Virtual Method Slot: 5
