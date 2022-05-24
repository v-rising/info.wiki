Type: Epic.OnlineServices.RTC.AddNotifyParticipantStatusChangedOptionsInternal:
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

	Field: m_RoomName
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04950750
		Ram Offset 0x184951350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_RoomName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049507C0
		Ram Offset 0x1849513c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04950670
		Ram Offset 0x184951270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTC.AddNotifyParticipantStatusChangedOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049505E0
		Ram Offset 0x1849511e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04950570
		Ram Offset 0x184951170
		Virtual Method Slot: 5
