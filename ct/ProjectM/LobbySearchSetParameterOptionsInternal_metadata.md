Type: Epic.OnlineServices.Lobby.LobbySearchSetParameterOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Parameter
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ComparisonOp
		Type: Epic.OnlineServices.ComparisonOp
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_Parameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EEE530
		Ram Offset 0x182eef730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.AttributeData
			Default Value: 
	Method: set_ComparisonOp:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ComparisonOp
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EEE450
		Ram Offset 0x182eef650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.LobbySearchSetParameterOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EEE490
		Ram Offset 0x182eef690
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EEE3F0
		Ram Offset 0x182eef5f0
		Virtual Method Slot: 5
