Type: Epic.OnlineServices.Sessions.UnregisterPlayersOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_SessionName
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_PlayersToUnregister
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_PlayersToUnregisterCount
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_SessionName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478F5F0
		Ram Offset 0x1847901f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_PlayersToUnregister:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478F560
		Ram Offset 0x184790160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478F4C0
		Ram Offset 0x1847900c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.UnregisterPlayersOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478F430
		Ram Offset 0x184790030
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478F3C0
		Ram Offset 0x18478ffc0
		Virtual Method Slot: 5
