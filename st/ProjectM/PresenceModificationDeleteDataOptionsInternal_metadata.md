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
		File Offset 0x04818AF0
		Ram Offset 0x1848196f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Presence.PresenceModificationDataRecordId[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04818A40
		Ram Offset 0x184819640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Presence.PresenceModificationDeleteDataOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04818A60
		Ram Offset 0x184819660
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048189E0
		Ram Offset 0x1848195e0
		Virtual Method Slot: 5
