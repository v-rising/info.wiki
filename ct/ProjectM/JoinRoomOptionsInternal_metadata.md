Type: Epic.OnlineServices.RTC.JoinRoomOptionsInternal:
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

	Field: m_ClientBaseUrl
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ParticipantToken
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_ParticipantId
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_Flags
		Type: Epic.OnlineServices.RTC.JoinRoomFlags
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_ManualAudioInputEnabled
		Type: System.Int32
		Offset in Defining Type: 0x34
		Has Default: False

	Field: m_ManualAudioOutputEnabled
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02439CB0
		Ram Offset 0x18243aeb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_RoomName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02439EE0
		Ram Offset 0x18243b0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ClientBaseUrl:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02439C40
		Ram Offset 0x18243ae40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ParticipantToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02439E70
		Ram Offset 0x18243b070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ParticipantId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02439E00
		Ram Offset 0x18243b000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_Flags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC8780
		Ram Offset 0x180cc9980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.RTC.JoinRoomFlags
			Default Value: 
	Method: set_ManualAudioInputEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02439D20
		Ram Offset 0x18243af20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_ManualAudioOutputEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02439D90
		Ram Offset 0x18243af90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02439940
		Ram Offset 0x18243ab40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTC.JoinRoomOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02439BB0
		Ram Offset 0x18243adb0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024398B0
		Ram Offset 0x18243aab0
		Virtual Method Slot: 5
