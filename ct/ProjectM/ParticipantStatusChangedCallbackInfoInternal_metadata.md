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
		File Offset 0x02AC2620
		Ram Offset 0x182ac3820
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 4

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x02AC2690
		Ram Offset 0x182ac3890
		Virtual Method Slot: 65535

	Method: get_RoomName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02AC2820
		Ram Offset 0x182ac3a20
		Virtual Method Slot: 65535

	Method: get_ParticipantId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x02AC2710
		Ram Offset 0x182ac3910
		Virtual Method Slot: 65535

	Method: get_ParticipantStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTC.RTCParticipantStatus
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: get_ParticipantMetadata:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTC.ParticipantMetadata[]
		File Offset 0x02AC2790
		Ram Offset 0x182ac3990
		Virtual Method Slot: 65535
