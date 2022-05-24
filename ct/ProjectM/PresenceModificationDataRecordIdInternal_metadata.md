Type: Epic.OnlineServices.Presence.PresenceModificationDataRecordIdInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Key
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_Key:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0203E0F0
		Ram Offset 0x18203f2f0
		Virtual Method Slot: 65535

	Method: set_Key:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203E160
		Ram Offset 0x18203f360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203E080
		Ram Offset 0x18203f280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Presence.PresenceModificationDataRecordId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203DFF0
		Ram Offset 0x18203f1f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203DF90
		Ram Offset 0x18203f190
		Virtual Method Slot: 5
