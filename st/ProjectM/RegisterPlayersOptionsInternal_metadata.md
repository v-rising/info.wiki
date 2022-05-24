Type: Epic.OnlineServices.Sessions.RegisterPlayersOptionsInternal:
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

	Field: m_PlayersToRegister
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_PlayersToRegisterCount
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_SessionName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A00910
		Ram Offset 0x184a01510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_PlayersToRegister:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A00880
		Ram Offset 0x184a01480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A00750
		Ram Offset 0x184a01350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.RegisterPlayersOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A007F0
		Ram Offset 0x184a013f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A006E0
		Ram Offset 0x184a012e0
		Virtual Method Slot: 5
