Type: Epic.OnlineServices.Presence.PresenceModificationSetStatusOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Status
		Type: Epic.OnlineServices.Presence.Status
		Offset in Defining Type: 0x4
		Has Default: False

	Method: set_Status:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0129BC80
		Ram Offset 0x18129ce80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Presence.Status
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBCFF0
		Ram Offset 0x181dbe1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Presence.PresenceModificationSetStatusOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203EAF0
		Ram Offset 0x18203fcf0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5
