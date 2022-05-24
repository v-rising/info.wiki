Type: Epic.OnlineServices.RTC.BlockParticipantOptionsInternal:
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

	Field: m_ParticipantId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_Blocked
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B4AD0
		Ram Offset 0x1847b56d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_RoomName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B4BB0
		Ram Offset 0x1847b57b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ParticipantId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B4B40
		Ram Offset 0x1847b5740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_Blocked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B4A60
		Ram Offset 0x1847b5660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B48E0
		Ram Offset 0x1847b54e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTC.BlockParticipantOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B4850
		Ram Offset 0x1847b5450
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B47D0
		Ram Offset 0x1847b53d0
		Virtual Method Slot: 5
