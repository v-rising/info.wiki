Type: Epic.OnlineServices.Lobby.AddNotifyRTCRoomConnectionChangedOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LobbyId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_LobbyId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04951600
		Ram Offset 0x184952200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04951670
		Ram Offset 0x184952270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04951520
		Ram Offset 0x184952120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.AddNotifyRTCRoomConnectionChangedOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04951490
		Ram Offset 0x184952090
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04951420
		Ram Offset 0x184952020
		Virtual Method Slot: 5
