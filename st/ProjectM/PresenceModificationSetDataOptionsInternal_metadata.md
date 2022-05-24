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
		File Offset 0x04818C90
		Ram Offset 0x184819890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Presence.DataRecord[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04818BE0
		Ram Offset 0x1848197e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Presence.PresenceModificationSetDataOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04818C00
		Ram Offset 0x184819800
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04818B80
		Ram Offset 0x184819780
		Virtual Method Slot: 5
