Type: Epic.OnlineServices.AntiCheatCommon.SetGameSessionIdOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_GameSessionId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: set_GameSessionId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D5CB0
		Ram Offset 0x1848d68b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D5BB0
		Ram Offset 0x1848d67b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.SetGameSessionIdOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D5C20
		Ram Offset 0x1848d6820
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D5B50
		Ram Offset 0x1848d6750
		Virtual Method Slot: 5
