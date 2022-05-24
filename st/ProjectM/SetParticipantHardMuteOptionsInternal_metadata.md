Type: Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_RoomName
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_TargetUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_Mute
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_RoomName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D74B0
		Ram Offset 0x1848d80b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_TargetUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D7520
		Ram Offset 0x1848d8120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_Mute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D7440
		Ram Offset 0x1848d8040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D7310
		Ram Offset 0x1848d7f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D7280
		Ram Offset 0x1848d7e80
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D7210
		Ram Offset 0x1848d7e10
		Virtual Method Slot: 5
