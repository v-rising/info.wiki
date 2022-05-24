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
		File Offset 0x049D9E30
		Ram Offset 0x1849daa30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_RoomName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049DA060
		Ram Offset 0x1849dac60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ClientBaseUrl:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D9DC0
		Ram Offset 0x1849da9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ParticipantToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D9FF0
		Ram Offset 0x1849dabf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ParticipantId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D9F80
		Ram Offset 0x1849dab80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_Flags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00830E10
		Ram Offset 0x180831a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.RTC.JoinRoomFlags
			Default Value: 
	Method: set_ManualAudioInputEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D9EA0
		Ram Offset 0x1849daaa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_ManualAudioOutputEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D9F10
		Ram Offset 0x1849dab10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D9AC0
		Ram Offset 0x1849da6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTC.JoinRoomOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D9D30
		Ram Offset 0x1849da930
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D9A30
		Ram Offset 0x1849da630
		Virtual Method Slot: 5
