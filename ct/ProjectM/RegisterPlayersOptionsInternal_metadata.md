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
		File Offset 0x025BCE70
		Ram Offset 0x1825be070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_PlayersToRegister:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BCDE0
		Ram Offset 0x1825bdfe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BCCB0
		Ram Offset 0x1825bdeb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.RegisterPlayersOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BCD50
		Ram Offset 0x1825bdf50
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BCC40
		Ram Offset 0x1825bde40
		Virtual Method Slot: 5
