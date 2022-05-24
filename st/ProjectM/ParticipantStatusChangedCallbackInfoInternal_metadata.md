Type: Epic.OnlineServices.RTC.ParticipantStatusChangedCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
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

	Field: m_ParticipantStatus
		Type: Epic.OnlineServices.RTC.RTCParticipantStatus
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_ParticipantMetadataCount
		Type: System.UInt32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: m_ParticipantMetadata
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x04B62DE0
		Ram Offset 0x184b639e0
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04B62E50
		Ram Offset 0x184b63a50
		Virtual Method Slot: 65535

	Method: get_RoomName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04B62FE0
		Ram Offset 0x184b63be0
		Virtual Method Slot: 65535

	Method: get_ParticipantId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04B62ED0
		Ram Offset 0x184b63ad0
		Virtual Method Slot: 65535

	Method: get_ParticipantStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTC.RTCParticipantStatus
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: get_ParticipantMetadata:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTC.ParticipantMetadata[]
		File Offset 0x04B62F50
		Ram Offset 0x184b63b50
		Virtual Method Slot: 65535
